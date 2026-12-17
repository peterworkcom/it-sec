# [Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)

**Topic:** Authentication
**Level:** Practitioner
**Goal:** Find a valid username, crack its password, open the account page.

**Lab login:** `wiener:peter`

---

## 1. The big idea

The login form leaks a secret through **time**.

- Wrong username -> server replies **fast**.
- Right username -> server replies **slow**.

The reason: the server only checks the password **if the username is real**.

- Checking a password takes time.
- A **long** password takes even more time.

So a slow reply is a clue. It means:
**"this username exists."**

There is also **IP blocking**. Too many tries and the IP is banned.
But the server trusts the **`X-Forwarded-For`** header.
A new value in that header = a new IP every time.

---

## 2. The bug in one picture

```mermaid
flowchart TD
    A[Login attempt arrives] --> B{Is the username real?}
    B -->|No| C[Skip password check]
    C --> D[Reply FAST]
    B -->|Yes| E[Check the password]
    E --> F[Reply SLOW]
    D --> G[Looks the same every time]
    F --> H[Stands out: username found]
```

---

## 3. How the attack works

```mermaid
sequenceDiagram
    participant Burp
    participant XFF as X-Forwarded-For
    participant Server

    Burp->>XFF: A fresh fake IP each time
    XFF->>Server: Login try with a long password
    Server-->>Burp: Fast reply (bad username)
    Burp->>XFF: Another fake IP
    XFF->>Server: Next username
    Server-->>Burp: SLOW reply (good username!)
```

---

## 4. The steps

### Step 1: Look around

- A bad login goes to **Repeater**.
- After many tries, the IP gets blocked.

### Step 2: Beat the IP block

- The **`X-Forwarded-For`** header is added.
- A new value acts as a new IP. The block is gone.

### Step 3: Spot the timing clue

- A real username is tried with a very long password.
- The reply comes back **slower** than for a fake name.

### Step 4: Find the username

- **Intruder** runs in **Pitchfork** mode.
  - Spot 1 = fake IP (to avoid the block).
  - Spot 2 = list of usernames.
  - Password = one long string.
- The username with the clearly **slower** reply is the real one.

### Step 5: Find the password

- A new **Intruder** attack runs.
  - Spot 1 = fake IP again.
  - Spot 2 = list of passwords.
  - Username = the one just found.
- The reply with status **302** (a redirect) marks the right password.

### Step 6: Solve it

- Logging in opens the account page.
- The lab is solved.

---

## 5. Why Pitchfork mode?

- **Pitchfork** walks two lists **side by side**.
- The IP list and the name list move together, one pair at a time.
- This gives a **fresh fake IP for every single try**.

---

## 6. How to fix it

- **Main fix:** Reply in the **same time**, whether the username is real or not.
- **Extra fix:** Show the **same vague message** for all failures ("login failed").
- **Don't trust headers:** `X-Forwarded-For` should never set rate limits. Use the real connection.
- **Add limits:** Slow down or lock after repeated failures.

---

## 7. Key takeaways

- Even **time** can leak a secret.
- A header the server trusts can undo its own protection.
- Good security stays **steady**, same reply, same speed, every time.

---

## Key words

| Word            | Simple meaning                            |
| --------------- | ----------------------------------------- |
| Enumeration     | Finding valid names by watching for clues |
| Timing attack   | Using reply speed as a clue               |
| X-Forwarded-For | A header that claims an IP; easy to fake  |
| Brute-force     | Trying many guesses until one works       |
| Pitchfork       | Burp mode that pairs two lists together   |
| 302             | A redirect reply; here it means success   |
