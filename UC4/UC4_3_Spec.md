# Use Case Specification: UC-4.3 Cancel Scheduled Shift

## 1. General Information
* **Use Case Name:** Cancel Scheduled Shift
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-4 Manage Shifts (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To void a Scheduled Shift that is no longer needed (e.g., the staff member is unavailable, demand changed, the shift was created in error), recording the reason for audit purposes and freeing the staff member from the assignment.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage shifts at their branch.
    * A Scheduled Shift exists with status "Scheduled" (UC-4.2).
* **Post-Conditions:**
    * The Scheduled Shift's status is updated to "Cancelled" in the central database.
    * The cancellation reason is persisted on the Scheduled Shift record.
    * The staff member is no longer counted as assigned to that shift; they become eligible to be assigned to another overlapping shift on the same date.

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Scheduled Shifts module.
2. System displays the current list of scheduled shifts at the Branch Manager's branch.
3. Branch Manager selects a Scheduled Shift with status "Scheduled".
4. System loads and displays the Scheduled Shift details (date, template, staff).
5. Branch Manager clicks the "Cancel" button.
6. System displays the cancellation form with a required reason field.
7. Branch Manager enters the cancellation reason and submits the form.
8. System updates the Scheduled Shift's status to "Cancelled" in the database and persists the cancellation reason on the record.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Notes
* Only Scheduled Shifts with status "Scheduled" can be cancelled. Shifts that have already started or completed are out of scope for cancellation in the MVP.
* The reason field is required at the UI level, so no further validation step is needed.
