# Use Case Specification: UC-9.2.2 Receive Purchase Order

## 1. General Information
* **Use Case Name:** Receive Purchase Order
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.2 Manage Purchase Orders (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To record that the goods listed on a Pending Purchase Order have physically arrived at the central warehouse, transitioning the Purchase Order to "Received" and adding the received quantities to the central warehouse inventory ledger.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Purchase Orders.
    * A Purchase Order exists with status "Pending" (UC-9.2.1).
    * The goods listed on the Purchase Order have physically arrived at the central warehouse in full.
* **Post-Conditions:**
    * The Purchase Order's status is updated to "Received" in the central database.
    * The central warehouse inventory ledger is increased by the received quantities for each line item.
    * The Purchase Order becomes available for payment (UC-9.2.3).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Purchase Orders module from the administration menu.
2. System loads and displays the current list of Purchase Orders.
3. System Admin selects a Purchase Order with status "Pending".
4. System loads and displays the Purchase Order details (supplier, line items, ordered quantities).
5. System Admin clicks the "Receive" button.
6. System displays the receive confirmation form.
7. System Admin ticks the "Confirm receipt" checkbox and submits the form.
8. System updates the Purchase Order's status to "Received" in the database.
9. System updates the central warehouse inventory ledger by adding the received quantities for each line item.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Notes
* This use case assumes full receipt only. Partial receipts are not supported in the MVP.
* The "Confirm receipt" checkbox is required for the form to be submittable, so no further validation step is needed.
