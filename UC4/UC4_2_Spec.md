# Use Case Specification: UC-4.2 Assign Staff to Shift

## 1. General Information
* **Use Case Name:** Assign Staff to Shift
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-4 Manage Shifts (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To create a Scheduled Shift instance by selecting a date, a shift template, and a staff member. The system pre-filters the staff dropdown to hide already-scheduled (conflicting) staff, ensuring a staff member cannot be double-booked for overlapping shifts on the same date.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage shifts at their branch.
    * At least one Shift Template exists at the Branch Manager's branch (UC-4.1).
    * At least one active staff account exists at the Branch Manager's branch (UC-10.1).
* **Post-Conditions:**
    * A new Scheduled Shift record (date + template + staff) is persisted with status "Scheduled".
    * The Scheduled Shift becomes available for cancellation (UC-4.3).

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Scheduled Shifts module.
2. System displays the current list of scheduled shifts at the Branch Manager's branch.
3. Branch Manager clicks the "Assign" button.
4. System displays the assign form with a date picker and a template dropdown (the staff dropdown is empty until a date and template are picked).
5. Branch Manager picks a date (today or a future date) and a shift template.
6. System checks for staff conflicts: for the selected date and template's time window, the system queries existing Scheduled Shifts to identify staff already assigned to overlapping shifts.
7. System displays the available staff dropdown, populated only with staff members at this branch who have no conflict for the selected date and template.
8. Branch Manager picks a staff member from the available dropdown.
9. Branch Manager submits the form.
10. System validates the input.
11. System persists the new Scheduled Shift record in the database with status "Scheduled".
12. System displays a success confirmation message.
13. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 10 of the Basic Flow, the system detects invalid input (e.g., date is in the past, template not selected, staff not selected, staff has become conflicted between dropdown rendering and submission).
1. System displays an error message highlighting the invalid fields.
2. Branch Manager reviews and fixes the input.
3. The flow loops back to Step 9 of the Basic Flow (Branch Manager re-submits the form).

## 4. Notes
* Conflict checking happens twice: first as a pre-filter (Step 6) to keep the dropdown clean, then again at validation (Step 10) as a defensive recheck.
* "Conflict" means: the staff member is already assigned to a Scheduled Shift on the same date whose time window overlaps with the selected template's time window.
* Scheduling is restricted to today and future dates; past-date scheduling is not supported in the MVP.
* Each "Assign" action creates exactly one Scheduled Shift for one staff member. To schedule multiple staff on the same template, the Branch Manager repeats the use case.
