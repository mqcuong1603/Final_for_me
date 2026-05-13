# Use Case Specification: UC-11.3 Change Password

## 1. General Information
* **Use Case Name:** Change Password
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-11 Authenticate (generalization)
* **Primary Actor:** User (Cashier, Kitchen Staff, Branch Manager, or System Admin)
* **Secondary Actors:** None
* **Goal:** To allow a logged-in user to change their own password by proving knowledge of the current one and choosing a new one that meets the system's complexity rules, so that they can rotate credentials periodically or replace a password they suspect may have been compromised.
* **Pre-Conditions:**
    * The user is currently authenticated (a valid session exists from UC-11.1).
    * The user has permission to change their own password (granted to all roles by default).
* **Post-Conditions:**
    * The user's password is updated in the central credential store.
    * The user's failed-attempt counter is reset to 0.
    * The user's existing session remains valid (the user is not logged out by this action).

## 2. Basic Flow (The Happy Path)
1. User opens the Change Password page (typically reached from the user menu).
2. System displays the Change Password form (current password, new password, confirm new password fields, plus submit button).
3. User enters their current password, the new password, and the new password again in the confirmation field.
4. User submits the form.
5. System validates the input.
6. System verifies the current password against the central credential store.
7. System updates the password to the new value and resets the failed-attempt counter to 0.
8. System displays a success confirmation message.
9. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 5 of the Basic Flow, the system detects invalid input. Validation rules are:
* All three fields are required.
* The new password must be at least 8 characters long.
* The new password must contain at least one letter and at least one digit.
* The new password must match the confirmation field.
* The new password must be different from the current password.

1. System displays a validation error message highlighting which rule failed.
2. The flow loops back to Step 2 of the Basic Flow (System redisplays the Change Password form).

## 4. Alternative Flow 2: Current Password Incorrect
**Trigger:** At Step 6 of the Basic Flow, the current password entered does not match the password stored for the user.
1. System displays the error message "Current password is incorrect."
2. The flow loops back to Step 2 of the Basic Flow (System redisplays the Change Password form).

## 5. Notes
* Failed attempts on the current-password verification step are **not** counted toward the login lockout (UC-11.1). Login lockout is only for failed login attempts on the Login page; failed password-change verifications do not lock the account, since the user is already authenticated.
* Admin-driven password resets (when a different user has forgotten their password) are not handled here. They are performed by the System Admin or Branch Manager via UC-6.2 (Edit BM Account) or UC-10.2 (Edit Local Staff Account), which include the password field.
* The user's existing session is preserved after a successful password change. The next login (after this session ends) will require the new password.
