# Use Case Specification: UC-10.2 Edit Local Staff Account

## 1. General Information
* **Use Case Name:** Edit Local Staff Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-10 Manage Local Staff Account (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To update the details of an existing local staff account at the Branch Manager's branch (e.g., correcting a phone number, updating the email, changing the role between Cashier and Kitchen Staff, resetting the password) so that authentication and shift-eligibility continue to reflect accurate data.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage local staff accounts at their branch.
    * At least one local staff account record exists at the Branch Manager's branch.
* **Post-Conditions:**
    * The selected Local Staff account record is updated in the central database with the new values.
    * The account remains scoped to the Branch Manager's branch.

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Local Staff module.
2. System loads and displays the current list of active local staff accounts at the Branch Manager's branch.
3. Branch Manager selects the local staff account to edit.
4. System loads the existing account data from the database.
5. System displays the edit form pre-populated with the current values.
6. Branch Manager modifies the desired fields (full name, username, email, phone, role, password, etc.).
7. Branch Manager submits the form.
8. System validates the input.
9. System updates the local staff account record in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., username conflict with another account, email conflict with another account, invalid email format, weak password).
1. System displays an error message highlighting the invalid fields.
2. Branch Manager reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (Branch Manager re-submits the form).

## 4. Notes
* The Branch Manager can only edit accounts scoped to their own branch. Cross-branch edits are not supported.
* Changing a staff member's role does not retroactively change their past shift assignments or order/KDS history; it only affects future assignments and access.
