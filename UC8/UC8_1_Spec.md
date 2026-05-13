# Use Case Specification: UC-8.1 Add Branch

## 1. General Information
* **Use Case Name:** Add Branch
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-8 Manage Branches (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To register a new physical branch (e.g., the flagship store, a newly opened suburban location) into the centralized system so that it can host its own staff, maintain its own local inventory ledger, and process orders through the POS as part of the bakery chain.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage branches.
* **Post-Conditions:**
    * A new Branch record is persisted in the central database with status "Active".
    * The new branch becomes available for assigning a Branch Manager (UC-6 Manage BM Account), for hosting local staff accounts (UC-10 Manage Local Staff Account), and for maintaining a local stock ledger via stock distributions (UC-5 Manage Stock Distributions).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Branches module from the administration menu.
2. System loads and displays the current list of active branches.
3. System Admin clicks the "Add" button.
4. System displays the new branch form.
5. System Admin enters the branch details (branch name, address, contact phone, operating hours, assigned Branch Manager, etc.).
6. System Admin submits the form.
7. System validates the input.
8. System persists the new branch record in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate branch name, invalid address format, invalid contact phone).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (System Admin re-submits the form).
