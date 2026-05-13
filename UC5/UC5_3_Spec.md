# Use Case Specification: UC-5.3 Cancel Stock Request

## 1. General Information
* **Use Case Name:** Cancel Stock Request
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-5 Manage Stock Distributions (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To void a Pending Stock Request that the branch no longer needs (e.g., the request was raised in error, demand changed, the branch found the items elsewhere), recording the reason for audit purposes and preventing the request from being approved.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage stock distributions for their branch.
    * A Stock Request exists with status "Pending" (UC-5.1).
* **Post-Conditions:**
    * The Stock Request status is updated to "Cancelled" in the central database.
    * The cancellation reason is persisted on the Stock Request record.
    * The Stock Request can no longer be approved (UC-9.3) or delivered (UC-5.2).

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Stock Requests module.
2. System loads and displays the current list of stock requests for the branch.
3. Branch Manager selects a Stock Request with status "Pending".
4. System loads and displays the Stock Request details.
5. Branch Manager clicks the "Cancel" button.
6. System displays the cancellation form with a required reason field.
7. Branch Manager enters the cancellation reason and submits the form.
8. System updates the Stock Request status to "Cancelled" in the database and persists the cancellation reason on the record.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Notes
* Only Stock Requests with status "Pending" can be cancelled. Approved and Delivered requests are out of scope for cancellation in the MVP (they would require central inventory rollback and dispatch reversal respectively).
* The reason field is required at the UI level, so no further validation step is needed.
