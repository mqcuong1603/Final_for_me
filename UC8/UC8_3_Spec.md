# Use Case Specification: UC-8.3 Archive Branch

## 1. General Information
* **Use Case Name:** Archive Branch
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-8 Manage Branches (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To deactivate a branch that is no longer in operation (e.g., a closed suburban location, a relocated storefront) so that it no longer appears in active selection lists for staff assignment, inventory transfers, or order routing, while preserving its historical record (past orders, past inventory transactions, past staff assignments) for reporting and auditing purposes.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage branches.
    * The target Branch record exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Branch record's status transitions to "Archived" in the database.
    * The archived branch no longer appears in active dropdowns when assigning staff, transferring inventory, or routing orders.
    * Historical records (past orders, past inventory transactions, past staff assignments) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Branches module from the administration menu.
2. System loads and displays the current list of active branches.
3. System Admin clicks the "Archive" action on the target branch row.
4. System displays a confirmation dialog asking the System Admin to confirm the archive action.
5. System Admin confirms the archive action.
6. System checks whether the branch is currently referenced by any active staff assignments, pending or in-progress orders, or non-zero local inventory.
7. System verifies that no active dependencies exist for this branch.
8. System updates the branch's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Branch In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the branch still has active staff assignments, pending or in-progress orders, or non-zero local inventory.
1. System blocks the archive action.
2. System displays a "Cannot archive — branch is in use" message, optionally listing the active dependencies (staff, orders, inventory) that prevent archiving.
3. The activity flow ends without modifying the branch record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the System Admin declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the branch record.
