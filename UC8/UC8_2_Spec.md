# Use Case Specification: UC-8.2 Edit Branch

## 1. General Information
* **Use Case Name:** Edit Branch
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-8 Manage Branches (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update the details of an existing branch (e.g., correcting the address after a relocation, updating the contact phone, adjusting operating hours, reassigning the Branch Manager) so that staff scheduling, customer-facing information, and chain-wide reporting continue to reflect accurate data.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage branches.
    * At least one branch record exists in the database.
* **Post-Conditions:**
    * The selected Branch record is updated in the central database with the new values.
    * Any active staff assignments, local inventory ledgers, and orders referencing this branch continue to function correctly with the updated data.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Branches module from the administration menu.
2. System loads and displays the current list of active branches.
3. System Admin selects the branch record to edit.
4. System loads the existing branch data from the database.
5. System displays the edit form pre-populated with the current values.
6. System Admin modifies the desired fields (branch name, address, contact phone, operating hours, assigned Branch Manager, etc.).
7. System Admin submits the form.
8. System validates the input.
9. System updates the branch record in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., name conflict with another branch, invalid address format, invalid contact phone).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
