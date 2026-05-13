# Use Case Specification: UC-4.1 Define Shift Template

## 1. General Information
* **Use Case Name:** Define Shift Template
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-4 Manage Shifts (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To create a reusable shift pattern (e.g., "Morning 6–2", "Evening 2–10") that can later be used to schedule staff at the Branch Manager's branch. Shift templates are scoped per-branch, so each Branch Manager defines their own patterns.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage shifts at their branch.
* **Post-Conditions:**
    * A new Shift Template record is persisted in the central database, scoped to the Branch Manager's own branch.
    * The Shift Template becomes available for use when assigning staff to shifts (UC-4.2).

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Shift Templates module.
2. System displays the current list of shift templates scoped to the Branch Manager's branch.
3. Branch Manager clicks the "Create" button.
4. System displays the new shift template form.
5. Branch Manager enters the template details (name, start time, end time).
6. Branch Manager submits the form.
7. System validates the input.
8. System persists the new Shift Template record in the database, scoped to the Branch Manager's branch.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, start time not earlier than end time, duplicate template name within this branch, invalid time format).
1. System displays an error message highlighting the invalid fields.
2. Branch Manager reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (Branch Manager re-submits the form).

## 4. Notes
* Shift template names must be unique within a single branch but may be reused across branches.
