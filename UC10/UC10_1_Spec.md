# Use Case Specification: UC-10.1 Create Local Staff Account

## 1. General Information
* **Use Case Name:** Create Local Staff Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-10 Manage Local Staff Account (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To register a new local staff account (e.g., a Cashier, a Kitchen Staff member) at the Branch Manager's branch, so that the staff member can subsequently log in, be assigned to shifts (UC-4.2), and operate the POS or KDS at that branch.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage local staff accounts at their branch.
* **Post-Conditions:**
    * A new Local Staff account record is persisted in the central database with status "Active".
    * The account is scoped to the Branch Manager's own branch.
    * The staff member can log in and is eligible to be assigned to shifts (UC-4.2) at this branch.

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Local Staff module.
2. System loads and displays the current list of active local staff accounts at the Branch Manager's branch.
3. Branch Manager clicks the "Create" button.
4. System displays the new local staff account form.
5. Branch Manager enters the staff details (full name, username, email, phone, role — Cashier or Kitchen Staff, initial password).
6. Branch Manager submits the form.
7. System validates the input.
8. System persists the new local staff account record in the database, scoped to the Branch Manager's branch.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate username, duplicate email, invalid email format, weak password, no role selected).
1. System displays an error message highlighting the invalid fields.
2. Branch Manager reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (Branch Manager re-submits the form).

## 4. Notes
* Local Staff accounts are scoped per-branch. A Branch Manager can only create staff accounts at their own branch.
