# Use Case Specification: UC-6.1 Create BM Account

## 1. General Information
* **Use Case Name:** Create BM Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-6 Manage BM Account (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To register a new Branch Manager account in the centralized system and assign that manager to a branch, so that the manager can subsequently log in, manage the branch's local staff, manage shifts, and request stock for that branch.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Branch Manager accounts.
    * At least one active branch exists in the database (UC-8.1).
* **Post-Conditions:**
    * A new Branch Manager account is persisted in the central database with status "Active".
    * The account is linked to the selected branch.
    * The Branch Manager can log in and access the modules scoped to their branch.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the BM Accounts module from the administration menu.
2. System loads and displays the current list of active Branch Manager accounts.
3. System Admin clicks the "Create" button.
4. System displays the new BM account form.
5. System Admin enters the account details (full name, username, email, phone, initial password) and selects the branch to assign the manager to.
6. System Admin submits the form.
7. System validates the input.
8. System persists the new Branch Manager account record in the database, linked to the selected branch.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate username, duplicate email, invalid email format, weak password, no branch selected, selected branch already has an active manager).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (System Admin re-submits the form).

## 4. Notes
* Each branch may have at most one active Branch Manager. If the selected branch already has an active manager, validation fails (Alternative Flow 1).
