# [Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)

**Topic:** Authentication: brute-force protection flaw
**Level:** Practitioner
**Goal:** Find Carlos's password, then open his account page.

---

## 1. Recon

The login page counts failed attempts.

After **3 wrong tries in a row**, the IP is blocked for a short time.

But the counter has a weak spot.

A **correct login** resets the counter back to zero.

So a wrong try and a right try can take turns.

The block never triggers.

```mermaid
flowchart TD
    A[Wrong login] --> B[Fail count goes up]
    B --> C{Count reached 3?}
    C -->|Yes| D[IP is blocked]
    C -->|No| E[Still allowed]
    F[Correct login] --> G[Fail count resets to 0]
    G --> E
```

---

## 2. Key words

| Word                 | Simple meaning                                                                   |
| -------------------- | -------------------------------------------------------------------------------- |
| **Brute-force**      | Try many passwords until one works.                                              |
| **IP block**         | The server stops a visitor's address for a while.                                |
| **Counter**          | A number that counts failed tries.                                               |
| **Pitchfork attack** | Two payload lists run side by side, in step. Row 1 with row 1, row 2 with row 2. |
| **302 response**     | A redirect. Here it means the login worked.                                      |
| **200 response**     | The login page loaded again. Here it means the login failed.                     |

---

## 3. The weak spot

```mermaid
flowchart LR
    A[Fail] --> B[Fail] --> C[Fail] --> D[Blocked]
    E[Fail] --> F[Right login] --> G[Reset] --> H[Fail] --> I[Right login] --> J[Reset]
    style D fill:#f8d7da,stroke:#842029
    style J fill:#d1e7dd,stroke:#0f5132
```

Three fails in a row cause a block.

A correct login in between stops that from happening.

---

## 4. Steps

### Step 1: Watch the login

- **Action:** A login is sent with a wrong password.
- **Result:** The POST `/login` request is captured.
- **Meaning:** This request can be repeated and changed.

### Step 2: Find the block

- **Action:** Three wrong logins are sent in a row.
- **Result:** The IP is blocked for a short time.
- **Meaning:** A failed-attempt limit is active.

### Step 3: Find the reset

- **Action:** A correct login is sent before the third fail.
- **Result:** No block happens.
- **Meaning:** A correct login resets the fail counter.

### Step 4: Build the attack

- **Action:** The request is sent to Intruder as a **pitchfork** attack.
- **Positions:** Both the username and the password are marked.
- **Meaning:** Each row pairs one username with one password.

### Step 5: Keep the order

- **Action:** The resource pool is set to **1 request at a time**.
- **Result:** Requests arrive in the exact order planned.
- **Meaning:** The alternating pattern stays correct.

### Step 6: Set the lists

The two lists move in step, row by row.

**Username list**: a valid name, then the target, over and over:

```
wiener
carlos
wiener
carlos
...
```

**Password list**: a known-good password, then a guess, matched row for row:

```
peter
<guess 1>
peter
<guess 2>
...
```

- **Meaning:** Every `wiener` row is a real login that resets the counter.
- **Meaning:** Every `carlos` row is one password guess.
- **Meaning:** The counter never reaches 3.

### Step 7: Read the results

- **Action:** The attack is started and runs to the end.
- **Filter:** Hide every **200** response.
- **Sort:** Order the rows by username.
- **Result:** One `carlos` row returns **302**.
- **Meaning:** That row's password is the right one.

### Step 8: Solve

- **Action:** A login is done as `carlos` with that password.
- **Result:** The account page opens.
- **Meaning:** The lab is marked as solved.

---

## 5. Request flow

```mermaid
sequenceDiagram
    participant I as Intruder
    participant S as Server
    I->>S: wiener + peter (correct)
    S-->>I: 302 - counter reset
    I->>S: carlos + guess 1 (wrong)
    S-->>I: 200 - fail, count = 1
    I->>S: wiener + peter (correct)
    S-->>I: 302 - counter reset
    I->>S: carlos + guess 2 (right)
    S-->>I: 302 - account found
```

---

## 6. Why it worked

- The counter reset on any success, not just the target account.
- A valid login between guesses kept the count under 3.
- One request at a time kept the pattern in order.

---

## 7. How to fix it

- Count failed attempts **per account**, not only per IP.
- Do not let a success for one account reset another's counter.
- Add rising delays after each failed try.
- Add multi-factor login so one password is not enough.
- Watch for odd patterns, such as logins that switch users fast.

---

## 8. Summary

- **Flaw:** The brute-force block can be skipped.
- **Cause:** A correct login resets the failed-attempt counter.
- **Fix:** Track failures per account and never reset on an unrelated success.
