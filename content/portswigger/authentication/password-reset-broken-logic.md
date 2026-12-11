# [Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)

**Goal:** reset **Carlos's** password, log in, open his **My account** page.

**Bug:** the reset form sends a **token** and a **username**. But the server **never checks the token** when you submit. So you can **change the username to carlos** and reset **his** password.

**Your login:** `wiener:peter`
**Victim username:** `carlos`

---

## 1. The idea in plain words

- A normal reset ties a **secret token** to **your** account.
- Here, the submit step **ignores the token**.
- It just trusts the **username** field you send.
- So you **blank the token** and **swap the username** to `carlos`.

---

## 2. The whole route as a picture

```mermaid
flowchart TD
    A["Forgot password, enter your own username (wiener)"] --> B["Open email, click the reset link"]
    B --> C["Submit a new password"]
    C --> D["Find POST /forgot-password in Burp, send to Repeater"]
    D --> E["Delete the token value in BOTH the URL and the body"]
    E --> F{"Does the reset still work?"}
    F -->|"Yes = token is not checked"| G["Request a fresh reset, send that POST to Repeater again"]
    G --> H["Delete the token value in URL and body again"]
    H --> I["Change the username field to carlos"]
    I --> J["Set any new password, send the request"]
    J --> K["Log in as carlos, open My account, solved"]
```

---

## 3. Phase 1: learn how reset works

**Step 1.** With Burp on, click **Forgot your password?** and enter **your own** username.

**Step 2.** Click **Email client**. Open the reset email, click the **link**, and set a **new password**.

**Step 3.** In Burp, go to **Proxy > HTTP history**. Look at the reset requests.

- The token sits in the **URL** as `temp-forgot-password-token`.
- The submit request **POST /forgot-password?temp-forgot-password-token** also carries the **username** as a hidden field.

**Step 4.** Send that **POST** to **Repeater**.

---

## 4. Phase 2: prove the token is ignored

**Step 5.** In Repeater, **delete the token value** in **two places**:

- in the **URL**
- in the **request body**

**Step 6.** Send it. The reset **still works**.
That proves the token is **not checked**.

---

## 5. Phase 3: reset Carlos's password

**Step 7.** In the browser, request a **fresh** reset and change your password again. Send the new **POST /forgot-password** to **Repeater**.

**Step 8.** In Repeater:

- **Delete the token value** in the **URL** and the **body**.
- Change the **username** field to **carlos**.
- Set the **new password** to anything you like.
- **Send** the request.

**Step 9.** Log in as **carlos** with that new password. Open **My account**. **Solved.**
