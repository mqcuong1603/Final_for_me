# Use Case Specification: UC-6.2 Edit BM Account

## 1. General Information
* **Use Case Name:** Edit BM Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-6 Manage BM Account (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update the details of an existing Branch Manager account (e.g., correcting a phone number, updating the email, reassigning the manager to a different branch, resetting the password) so that authentication and branch-scoped permissions continue to reflect accurate data.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Branch Manager accounts.
    * At least one Branch Manager account record exists in the database.
* **Post-Conditions:**
    * The selected Branch Manager account record is updated in the central database with the new values.
    * If the branch assignment changed, the manager is now scoped to the new branch and no longer has access to the previous branch's modules.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the BM Accounts module from the administration menu.
2. System loads and displays the current list of active Branch Manager accounts.
3. System Admin selects the Branch Manager account to edit.
4. System loads the existing account data from the database.
5. System displays the edit form pre-populated with the current values, including the currently assigned branch.
6. System Admin modifies the desired fields (full name, username, email, phone, password, assigned branch, etc.).
7. System Admin submits the form.
8. System validates the input.
9. System updates the Branch Manager account record in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., username conflict with another account, email conflict with another account, invalid email format, weak password, the newly selected branch already has an active manager).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
