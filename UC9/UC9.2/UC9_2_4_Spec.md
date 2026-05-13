# Use Case Specification: UC-9.2.4 Cancel Purchase Order

## 1. General Information
* **Use Case Name:** Cancel Purchase Order
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.2 Manage Purchase Orders (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To void a Pending Purchase Order that is no longer needed (e.g., the order was raised in error, the supplier became unavailable, requirements changed), recording the reason for audit purposes and preventing the Purchase Order from progressing to receipt or payment.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Purchase Orders.
    * A Purchase Order exists with status "Pending" (UC-9.2.1).
* **Post-Conditions:**
    * The Purchase Order's status is updated to "Cancelled" in the central database.
    * The cancellation reason is persisted on the Purchase Order record.
    * The Purchase Order can no longer be received (UC-9.2.2) or paid (UC-9.2.3).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Purchase Orders module from the administration menu.
2. System loads and displays the current list of Purchase Orders.
3. System Admin selects a Purchase Order with status "Pending".
4. System loads and displays the Purchase Order details.
5. System Admin clicks the "Cancel" button.
6. System displays the cancellation form with a required reason field.
7. System Admin enters the cancellation reason and submits the form.
8. System updates the Purchase Order's status to "Cancelled" in the database and persists the cancellation reason on the record.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Notes
* Only Purchase Orders with status "Pending" can be cancelled. Received and Paid Purchase Orders are out of scope for cancellation in the MVP (they would require inventory rollback and refund handling respectively).
* The reason field is required at the UI level, so no further validation step is needed.
