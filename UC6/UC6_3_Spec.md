# Use Case Specification: UC-6.3 Archive BM Account

## 1. General Information
* **Use Case Name:** Archive BM Account
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-6 Manage BM Account (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To deactivate a Branch Manager account that is no longer in use (e.g., the manager left the company, was reassigned to a non-management role) so that the account can no longer log in and is removed from active selection lists, while preserving its historical record (past shift assignments, past stock requests, past audit entries) for reporting and compliance purposes.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Branch Manager accounts.
    * The target Branch Manager account exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Branch Manager account's status transitions to "Archived" in the database.
    * The archived account can no longer authenticate into the system.
    * The archived account no longer appears in active dropdowns when assigning a manager to a branch (UC-8.1, UC-8.2).
    * Historical records (past shift assignments, past stock requests, past audit entries) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the BM Accounts module from the administration menu.
2. System loads and displays the current list of active Branch Manager accounts.
3. System Admin clicks the "Archive" action on the target Branch Manager account row.
4. System displays a confirmation dialog asking the System Admin to confirm the archive action.
5. System Admin confirms the archive action.
6. System checks whether the Branch Manager has any open dependencies (e.g., Pending Stock Requests, future Scheduled Shifts assigned by this manager).
7. System verifies that no blocking dependencies exist for this account.
8. System updates the account's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Account In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the Branch Manager still has open dependencies (e.g., Pending Stock Requests, future Scheduled Shifts).
1. System blocks the archive action.
2. System displays a "Cannot archive — account has open dependencies" message, optionally listing the dependencies (Stock Requests, Scheduled Shifts) that prevent archiving.
3. The activity flow ends without modifying the account record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the System Admin declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the account record.

## 5. Notes
* The branch previously assigned to this manager is left without an active manager. The System Admin should subsequently assign a new manager to the branch via UC-6.1 (Create BM Account) or UC-6.2 (Edit BM Account) to keep operations running.
