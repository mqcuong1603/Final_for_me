# Use Case Specification: UC-10.3 Archive Local Staff Account

## 1. General Information
* **Use Case Name:** Archive Local Staff Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-10 Manage Local Staff Account (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To deactivate a local staff account that is no longer in use (e.g., the staff member resigned, was transferred to another branch, was terminated) so that the account can no longer log in and is removed from active selection lists for shift assignment, while preserving its historical record (past shift assignments, past orders processed, past KDS activity) for reporting and compliance purposes.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage local staff accounts at their branch.
    * The target Local Staff account exists in the database with status "Active" and is scoped to the Branch Manager's branch.
* **Post-Conditions:**
    * The selected Local Staff account's status transitions to "Archived" in the database.
    * The archived account can no longer authenticate into the system.
    * The archived account no longer appears in the available-staff dropdown when assigning staff to shifts (UC-4.2).
    * Historical records (past shift assignments, past orders, past KDS activity) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Local Staff module.
2. System loads and displays the current list of active local staff accounts at the Branch Manager's branch.
3. Branch Manager clicks the "Archive" action on the target staff account row.
4. System displays a confirmation dialog asking the Branch Manager to confirm the archive action.
5. Branch Manager confirms the archive action.
6. System checks whether the staff member is currently assigned to any future Scheduled Shifts (status "Scheduled", date today or later).
7. System verifies that no future Scheduled Shifts reference this staff member.
8. System updates the account's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Account In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the staff member is still assigned to one or more future Scheduled Shifts.
1. System blocks the archive action.
2. System displays a "Cannot archive — staff has future scheduled shifts" message, optionally listing the upcoming shifts that prevent archiving.
3. The activity flow ends without modifying the account record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the Branch Manager declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the account record.

## 5. Notes
* To resolve "Account In Use" (Alternative Flow 1), the Branch Manager should first cancel the staff member's future Scheduled Shifts (UC-4.3), then retry the archive action.
* The Branch Manager can only archive accounts scoped to their own branch.
