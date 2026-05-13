# Use Case Specification: UC-11.1 Login

## 1. General Information
* **Use Case Name:** Login
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-11 Authenticate (generalization)
* **Primary Actor:** User (Cashier, Kitchen Staff, Branch Manager, or System Admin)
* **Secondary Actors:** None
* **Goal:** To authenticate a user against the central credential store using a username and password, establish an authenticated session for the user, and route them to the home page that corresponds to their role, so that they can access the modules they are permitted to use.
* **Pre-Conditions:**
    * The user has an active account in the system (created via UC-6.1, UC-10.1, or pre-provisioned for the System Admin).
    * The user is not currently authenticated in the same browser session.
* **Post-Conditions:**
    * On success: an authenticated session is created for the user, the user's role is loaded, and the user lands on the role-specific home page.
    * On failure: no session is created; the failed-attempt counter for that username is incremented, and if it reaches 5, the account is locked for 15 minutes.

## 2. Basic Flow (The Happy Path)
1. User opens the Login page.
2. System displays the login form (username field, password field, submit button).
3. User enters their username and password.
4. User submits the form.
5. System validates the credentials against the central credential store.
6. System checks the account's lockout status.
7. System verifies that the account is not currently locked.
8. System creates an authenticated session for the user and loads the user's role.
9. System redirects the user to the role-specific home page (POS for Cashier, KDS for Kitchen Staff, Branch Dashboard for Branch Manager, Admin Dashboard for System Admin).
10. The use case concludes successfully.

## 3. Alternative Flow 1: Invalid Credentials
**Trigger:** At Step 5 of the Basic Flow, the system finds no account matching the username, or the password does not match.
1. System increments the failed-attempt counter for the entered username.
2. System checks whether the failed-attempt counter has reached 5.
3. System confirms the counter is below 5.
4. System displays the error message "Invalid username or password."
5. The flow loops back to Step 2 of the Basic Flow (System redisplays the login form).

## 4. Alternative Flow 2: Lockout Triggered
**Trigger:** At Step 2 of Alternative Flow 1, the failed-attempt counter has just reached 5.
1. System sets the account's lockout status to "Locked" with a 15-minute auto-unlock timestamp.
2. System displays the message "Account locked. Try again in 15 minutes."
3. The use case ends without creating a session.

## 5. Alternative Flow 3: Account Already Locked
**Trigger:** At Step 7 of the Basic Flow, the system finds that the account is currently locked (lockout timestamp is in the future), even though the credentials submitted were valid.
1. System displays the message "Account locked. Try again later."
2. The use case ends without creating a session.

## 6. Notes
* Lockout duration is 15 minutes from the moment the 5th failed attempt is recorded. After 15 minutes the account auto-unlocks and the failed-attempt counter resets to 0.
* A successful login also resets the failed-attempt counter to 0.
* Archived accounts (UC-6.3, UC-10.3) are treated as invalid credentials in Step 5 — the system does not differentiate between "no such account", "wrong password", and "account archived" in the error message shown to the user.
* In Alternative Flow 3, the "Account locked. Try again later." message intentionally does not display the exact remaining minutes, so that an attacker probing the system cannot use the precise countdown to confirm a valid username.
* This use case covers only the credential check (Authenticate). Per-action permission checks (Authorize) are handled as preconditions inside each individual use case, not here.
