# [Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)

**Lab:** PortSwigger Web Security Academy
**Topic:** Authentication: username enumeration + password brute-force

---

## 1. The Goal

Find a valid username. Then find its password. Then log in.

The login page gives a tiny clue when the username is **real**.

---

## 2. The Big Idea

The error message looks the same for every login.

But for a **real** username, the message is **slightly different**.

That tiny difference is the leak.

```mermaid
flowchart TD
    A[Try a username] --> B{Is it real?}
    B -->|No| C["Invalid username or password."]
    B -->|Yes| D["Invalid username or password"]
    C --> E[Normal message - ends with a dot]
    D --> F[Odd message - no dot, trailing space]
    F --> G[This is a real user!]
```

**Note the clue:** the normal message ends with a full stop `.`
The odd one has **no full stop** and a trailing space.

---

## 3. Steps: Find the Username

Do one action at a time.

1. Turn on **Burp Proxy**.
2. On the login page, submit a **fake** username and password.
3. Find the `POST /login` request.
4. Send it to **Intruder**.
5. Mark the **username** as the payload spot.
6. Paste in the username wordlist.
7. Start the attack.

Then read the results:

8. Click each result and look at the error message.
9. Find the odd one: **no full stop** at the end.
10. That username is **real**. Write it down.

> **Free-plan tip:** Burp Pro has "Grep - Extract" to show the message in a column.
> On the free plan you just **click through each response** and spot the odd one by eye.

---

## 4. Steps: Find the Password

1. Go back to **Intruder**.
2. Put your **real username** in the request.
3. Mark the **password** as the payload spot.

```
username=carlos&password=§invalid§
```

4. Clear the username list.
5. Paste in the password wordlist.
6. Start the attack.

Then read the results:

7. Look at the **status code** column.
8. Find the request with a **302** response.
9. A **302** means a redirect: the login worked.
10. That password is **correct**. Write it down.

```mermaid
flowchart LR
    A[Try each password] --> B{Status code?}
    B -->|200| C[Wrong - stays on login]
    B -->|302| D[Right - redirects you in]
    D --> E[This is the password!]
```

---

## 5. Finish

1. Go to the login page.
2. Log in with the username and password.
3. Open the account page.
4. Lab solved.

---

## 6. Why It Worked

The server did **not** treat all logins the same way.

A real username made the code take a **slightly different path**.
That path returned a **slightly different message**.

An attacker can see that difference and learn who is real.

---

## 7. How to Fix It (in real code)

- Return the **exact same** message for every failed login.
- Same wording. Same spacing. Same status code. Same timing.
- Add **rate limiting** so brute-force is slow and gets blocked.
- Use **multi-factor authentication** (MFA).

---

## 8. Key Words

- **Enumeration**: working out what is valid by testing many options.
- **Brute-force**: trying many passwords until one works.
- **Payload**: a value Intruder swaps in, like each username.
- **302**: a redirect reply; here it means login succeeded.
- **Grep - Extract**: a Burp Pro feature that pulls text into a column.
