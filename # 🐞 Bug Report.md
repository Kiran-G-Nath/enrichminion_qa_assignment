# 🐞 Bug Report

| Field | Description |
|--------|--------------|
| **Bug ID** | BUG-001 |
| **Title** | Invalid Error message when login with empty password |
| **Severity** | Medium |
| **Module** | Signup (UI) |
| **Environment** | Chrome v118 / Windows 11 |
| **Reported By** | Kiran  |
| **Date** | 2025-11-03 |

---

###  Steps to Reproduce
1. Go to `https://enrichminion.vercel.app/signup`
2. Leave password fields empty
3. Click the **Signup** button

---

###  Expected Result
The app should show validation errors like “Password is required”.

---

### Actual Result
The error message shows invalid login credentials

---

###  Root Cause
- Frontend missing required field validation  
- 

---



-------------------------------------------------------------------------
# BUG-002: Login div misaligned over Enrich Minion title

**Severity:** Medium  
**Module:** Login (UI)

### Steps to Reproduce
1. Open https://enrichminion.vercel.app/login
2. Observe the positioning of the Login form relative to the Enrich Minion title

### Expected Result
- Login div should be **properly aligned below the Enrich Minion title**
- Visual hierarchy and spacing should be consistent

### Actual Result
- Login div is slightly **overlapping or too close** to the Enrich Minion title
- Alignment looks unprofessional and inconsistent

### Root Cause
- Frontend CSS/layout issue (likely margin/padding or flex/grid misalignment)


-------------------------------------------------------
# BUG-003: Alert "Anonymous sign-ins are disabled" shown for empty fields

**Severity:** High  
**Module:** Signup (Authentication / UI)

### Steps to Reproduce
1. Open https://enrichminion.vercel.app/signup
2. Leave both **username** and **password** fields empty
3. Click **Signup**
4. Observe the alert

###  Expected Result
- Show validation errors for empty fields:
  - "Username is required"
  - "Password is required"
- Form should **not** submit to backend

###  Actual Result
- Alert shows: “Anonymous sign-ins are disabled”
- Form submits (or tries to submit) without input, confusing the user

### Root Cause
- Frontend missing proper **required field validation**
- Backend rejects empty payload with a generic “anonymous sign-ins” message



--------------------------------------------------------
# BUG-004: No logout or navigation option on Enrichment home page

**Severity:** High  
**Module:** Enrichment Home Page (UI/UX)

### Steps to Reproduce
1. Open https://enrichminion.vercel.app/login
2. Enter valid credentials and log in
3. Observe the Enrichment home page

###  Expected Result
- User should see a **Logout button** or a link to return to the login page  
- Session management should be clear and accessible

###  Actual Result
- No logout button or navigation to login page is visible  
- User cannot exit the session from this page

### Root Cause
- Frontend missing **navigation / session management elements**


-----------------------------------------------------------------
# BUG-005: Name field accepts numbers

**Severity:** Medium  
**Module:** Signup / User Input Validation

### Steps to Reproduce
1. Open https://enrichminion.vercel.app/signup
2. Enter numbers in the **Name** field (e.g., "12345")
3. Fill other required fields with valid data
4. Click **Signup**

###  Expected Result
- Name field should **only accept letters**  
- Show validation error if numbers are entered: "Name cannot contain numbers"

###  Actual Result
- Name field accepts numeric input  
- Form submission proceeds without any warning

### Root Cause
- Frontend missing **input validation / regex check** for Name field

----------------------------------------
# BUG-006: Phone Finder CSV re-upload fails after deleting file

**Severity:** High  
**Module:** Enrichment → Phone Finder (File Upload)

### Steps to Reproduce
1. Login and navigate to the Enrichment module  
2. Go to **Phone Finder**
3. Upload a valid CSV file
4. Click **Delete File** to remove the uploaded CSV
5. Attempt to **re-upload the same CSV file**
6. Observe that the file **is not uploaded** and **no error message** is displayed

###  Expected Result
- After deleting a file, the same file should be **re-uploadable**  
- If there is an error, it should show a **clear message** (e.g., “File upload failed”)

###  Actual Result
- Re-uploading the same CSV **does not work**  
- No error message is shown, leaving the user confused

### Root Cause
- Frontend may not be resetting the file input after deletion  
- Backend may reject the same file without returning an error  
- Likely a **frontend + backend coordination issue**


-----------------------------------------------------------

# BUG-07: "Time taken: undefined" shown after CSV upload in Enrichment modules

**Severity:** Medium  
**Module:** Enrichment → Phone Finder / Email Finder / LinkedIn Finder

### Steps to Reproduce
1. Login and navigate to the Enrichment module  
2. Open any sub-module: **Phone Finder**, **Email Finder**, or **LinkedIn Finder**  
3. Upload a valid CSV file  
4. Select and map the required columns  
5. Click **Upload**  
6. Observe the alert message

###  Expected Result
- After uploading, the alert should confirm success clearly, e.g.:  
  > “CSV file uploaded successfully. Time taken: 5.2s”  
- The **time taken** value should display a valid number (upload duration)

###  Actual Result
- Alert shows:  
  > “CSV file uploaded successfully. Time taken: undefined”  
- Indicates a missing or improperly handled variable in code

### Root Cause
- Frontend issue


--------------------------------------------------------------------
### 🐞 Bug 08
**Title:** “Sign in with Google” redirects to error page after click  

**Severity:** High  
**Priority:** P1  

---

### Steps to Reproduce:
1. Go to [https://enrichminion.vercel.app/login](https://enrichminion.vercel.app/login)  
2. Click the **“Sign in with Google”** button.  
3. Observe what happens after the redirect.

---

### Expected Result:
User should be redirected to Google’s authentication screen and then back to the app’s home page after successful login.  

---

###  Actual Result:
After clicking “Sign in with Google,” the page redirects to an **error page** instead of the Google sign-in screen.

---

------------------------------------------------------------------------
### 🐞 Bug ID: AUTH-004
**Title:** Password reset email not received and "Rate limit exceeded" error shown on retry  

**Severity:** High  
**Priority:** P1  

---

### 🧩 Steps to Reproduce:
1. Go to [https://enrichminion.vercel.app/login](https://enrichminion.vercel.app/login)  
2. Click **“Forgot Password”**.  
3. A dialog/window appears asking for the registered email address.  
4. Enter a valid registered email (e.g., test@example.com) and click **Send Reset Link**.  
5. Wait for reset link email.  
6. Try clicking **Send Reset Link** again with the same email.

---

###  Expected Result:
- A password reset link should be sent to the provided email.  
- User should receive an email within a short time.  
- On retry, it should either resend the link or show a user-friendly cooldown message like “You can request again after 60 seconds.”

---

###  Actual Result:
- No reset email is received.  
- On retry, the app displays **“Rate limit exceeded”** error message, preventing further attempts.  

---


