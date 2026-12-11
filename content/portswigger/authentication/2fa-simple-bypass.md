# [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

**Goal:** get into **Carlos's** account page.

**Bug:** the site asks for a 2FA code, but it **does not check** that you passed 2FA before showing your account. You can just **skip to the account page**.

**Your login:** `wiener:peter`
**Victim:** `carlos:montoya`

---

## 1. The idea in plain words

- Logging in happens in **two steps**: password, then **2FA code**.
- The account page **trusts** that you are at step two.
- But it **never confirms** you finished the code step.
- So after the password step, you **go straight to the account URL**.

You do **not** need Carlos's 2FA code at all.

---

## 2. The bypass as a picture

```mermaid
sequenceDiagram
    participant Y as "You"
    participant S as "Site"
    Y->>S: Log in as your own account (wiener:peter)
    S-->>Y: 2FA code sent, you reach /my-account
    Note over Y: Note the account URL
    Y->>S: Log out
    Y->>S: Log in as carlos:montoya
    S-->>Y: Now asks for the 2FA code
    Note over Y: You do NOT have Carlos's code
    Y->>S: Type /my-account in the address bar
    S-->>Y: Account page loads, no 2FA check
    Note over Y,S: Lab solved
```

---

## 3. Steps

**Step 1.** Log in with **your own** account `wiener:peter`.

**Step 2.** Your 2FA code arrives by email. Click the **Email client** button to read it, and finish logging in.

**Step 3.** Open your **account page**. **Write down the URL** (it is `/my-account`).

**Step 4.** **Log out.**

**Step 5.** Log in as the victim: `carlos:montoya`.

**Step 6.** It now asks for the **2FA code**. You do **not** have it — that is fine.

**Step 7.** In the address bar, **type the URL** you noted: `/my-account`.

**Step 8.** The page **loads**. **Solved.**
