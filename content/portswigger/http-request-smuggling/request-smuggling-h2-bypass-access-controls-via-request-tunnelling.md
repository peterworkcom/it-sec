# [Bypassing access controls via HTTP/2 request tunnelling](https://portswigger.net/web-security/request-smuggling/advanced/request-tunnelling/lab-request-smuggling-h2-bypass-access-controls-via-request-tunnelling)

**Goal:** Reach the admin panel at `/admin` as the **administrator**, then delete the user **carlos**.

**Why it's vulnerable:**

- The front-end server **downgrades** HTTP/2 requests to HTTP/1.1.
- It does **not clean header names** properly.
- So you can hide newline characters (`\r\n`) inside a header name.
- Those newlines let you **inject a whole second request**.

**The twist:**

- The front-end does **not reuse** its connection to the back-end.
- So normal request smuggling does **not** work here.
- But **request tunnelling** still does.

**The challenge:**

- The front-end adds secret **client-authentication headers** to every request.
- You cannot see them.
- You must find a way to **leak** them first.

---

## Key terms (plain language)

**HTTP/2 downgrade**: The front-end speaks HTTP/2 to you, but HTTP/1.1 to the back-end. It rewrites your request. That rewrite is where things go wrong.

**CRLF injection**: `CR` + `LF` means `\r\n`. These two characters mark the end of a line in HTTP/1.1. If you can sneak them into a header name, you can start a brand-new line: and a brand-new request.

**Request tunnelling**: You hide a second request _inside_ your first one. The back-end runs both. Because the connection is not shared, the hidden reply comes back to **you** (not another user). That is the key difference from classic smuggling.

---

## How the attack works

```mermaid
flowchart TD
    A["1. You (the attacker)<br/>Send one HTTP/2 request"]
    B["2. Front-end server<br/>Downgrades it, adds secret headers"]
    C["3. Hidden second request<br/>Smuggled inside a header name"]
    D["4. Back-end server<br/>Runs it, reply comes back to you"]

    A --> B
    B --> C
    C --> D

    style A fill:#3a3a3a,stroke:#888,color:#fff
    style B fill:#1d4e89,stroke:#3b82c4,color:#fff
    style C fill:#7a2d1a,stroke:#c05a35,color:#fff
    style D fill:#1d4e89,stroke:#3b82c4,color:#fff
```

In short:

1. You send **one** HTTP/2 request.
2. The front-end downgrades it and adds its secret headers.
3. A **hidden** request is tucked inside a header name.
4. The back-end runs the hidden request and the reply returns to you.

You use that reply first to **leak the secret headers**, then to **send an admin request** with those headers attached.

---

## Step-by-step solution

### Step 1: Confirm the CRLF injection

- Send the `GET /` request to **Burp Repeater**.
- In the **Inspector**, open **Request Attributes** and set the protocol to **HTTP/2**.
- Add a new header. Put this in the **name** field, and `xyz` in the **value** field:

```
foo: bar\r\n
Host: abc
```

- Send it. The error response shows the server **processed your injected Host**.
- That confirms CRLF injection via header names works.

### Step 2: Find a reflection point

- The lab's **search** function reflects your query back in the response.
- Send a `GET /?search=duck` request to Repeater and upgrade it to **HTTP/2**.
- Right-click -> **Change request method** -> switch to **POST**.
- Send it. Search still works with the parameter in the **body**. Good: you now have a place where output is reflected.

### Step 3: Leak the hidden headers

- Add a header. In the **name** field, inject a large `Content-Length` and a second `search` parameter:

```
foo: bar\r\n
Content-Length: 150\r\n
\r\n
search=
```

- For the value anything can go.
- In the main body, **add extra characters** to the original search value until the request is **longer** than your smuggled `Content-Length`.
- Send it. The response now reflects the headers the front-end quietly added:

```
0 search results for 'x: xyz
Content-Length: 644
cookie: session=YOUR-SESSION-COOKIE
X-SSL-VERIFIED: 0
X-SSL-CLIENT-CN: null
X-FRONTEND-KEY: YOUR-UNIQUE-KEY
```

Those three `X-...` headers are the **client-authentication headers**. Write down your real `X-FRONTEND-KEY` value.

### Step 4: Smuggle an admin request

- Change the request method to **HEAD**.
- Edit your malicious header so it tunnels a request for the admin panel.
- Include all three auth headers, with the **real** key from Step 3:

```
foo: bar\r\n
\r\n
GET /admin HTTP/1.1\r\n
X-SSL-VERIFIED: 1\r\n
X-SSL-CLIENT-CN: administrator\r\n
X-FRONTEND-KEY: YOUR-UNIQUE-KEY\r\n
\r\n
```

- For the value anything can go.
- Send it. You get an error: **not enough bytes received**.
- Reason: the `/admin` page is longer than the tunnelled reply can return.

### Step 5: Point at a shorter page

- Change the `:path` pseudo-header to a page that returns **less** content. Use `/login`.
- Send it again.
- You should now see the start of the **tunnelled HTTP/1.1 response** nested inside your main response.

### Step 6: Delete carlos

- In that tunnelled response, find the delete URL: `/admin/delete?username=carlos`.
- Update the **path** of your tunnelled request (the smuggled one) to that URL.
- Resend it.
- You will likely see an error response: but **carlos is deleted** and the **lab is solved**.

---

## Summary / key takeaways

- The root cause is **HTTP/2 downgrading + poor header-name sanitisation**.
- `\r\n` inside a **header name** = **CRLF injection** = a hidden request.
- Because the connection is **not reused**, this is **tunnelling**, not classic smuggling: the reply comes back to **you**.
- The clever part is a **two-stage** attack: first **leak** the secret headers, then **replay** them to act as the administrator.
- Always point the tunnelled request at a **short page** so the nested reply fits.
