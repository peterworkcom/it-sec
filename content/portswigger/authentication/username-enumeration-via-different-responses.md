# [Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

**Goal:** find a valid **username**, brute-force its **password**, open the account page.

**Bug:** the login page gives **different replies** for a wrong username vs a wrong password. That leak tells you which usernames are real.

**Tool:** Burp **Intruder**.

---

## 1. The idea in plain words

- Wrong **username** -> the page says **"Invalid username"**.
- Real username, wrong **password** -> the page says **"Incorrect password"**.
- Those two replies are **not the same length**.
- So the **odd one out** points to a **real user**.

Do it in **two phases**:

1. Find the username.
2. Find the password.

---

## 2. The whole route as a picture

```mermaid
flowchart TD
    A["Submit login: test username + any password"] --> B["Find POST /login in Burp HTTP history"]
    B --> C["Send to Intruder, mark username as payload"]
    C --> D["Load candidate usernames, Sniper attack"]
    D --> E["Start attack, sort by Length column"]
    E --> F{"One reply has a different length"}
    F -->|"it says Incorrect password"| G["That row = valid username"]
    G --> H["Clear positions, set that username, mark password"]
    H --> I["Load candidate passwords, start attack"]
    I --> J{"One reply is 302, not 200"}
    J -->|"302 = login worked"| K["That row = password"]
    K --> L["Log in, open account page, solved"]
```

---

## 3. Phase 1: find the username

**Step 1.** With Burp on, submit a **fake** username and password on the login page.

**Step 2.** Go to **Proxy > HTTP history**. Find the **POST /login** request.

**Step 3.** Highlight the **username** value -> **send to Intruder**.

**Step 4.** In Intruder:

- The username is already a payload spot (`§...§`).
- Leave the **password** as any fixed value.
- Make sure it is a **Sniper** attack.

**Step 5.** In **Payloads**:

- Type = **Simple list**.
- Paste the **candidate usernames**.
- Click **Start attack**.

**Step 6.** When done, click the **Length** column to **sort**.

- One row is **longer** than the rest.
- Open it: it says **"Incorrect password"**, not "Invalid username".
- **Write down that username.**

---

## 4. Phase 2: find the password

**Step 7.** Back in Intruder, click **Clear §**.

**Step 8.** Set the username to the **real one**. Put the payload spot on the **password**:

```
username=identified-user&password=§invalid-password§
```

**Step 9.** In **Payloads**, remove the usernames, paste the **candidate passwords**. Click **Start attack**.

**Step 10.** Look at the **Status** column.

- Most are **200**.
- **One is 302** -> that login **worked**.
- **Write down that password.**

**Step 11.** Log in with the username + password. Open the **account page**. **Solved.**
