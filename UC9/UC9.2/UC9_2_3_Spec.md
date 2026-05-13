# Use Case Specification: UC-9.2.3 Pay Purchase Order

## 1. General Information
* **Use Case Name:** Pay Purchase Order
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.2 Manage Purchase Orders (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To record that a Received Purchase Order has been settled with the supplier (e.g., bank transfer issued, cash handed over, cheque dispatched), transitioning the Purchase Order to "Paid" and persisting a corresponding payment record for accounting.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Purchase Orders.
    * A Purchase Order exists with status "Received" (UC-9.2.2).
    * The actual payment to the supplier has already been executed outside the system.
* **Post-Conditions:**
    * The Purchase Order's status is updated to "Paid" in the central database.
    * A new Payment record (method, date, amount) is persisted in the database, linked to the Purchase Order.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Purchase Orders module from the administration menu.
2. System loads and displays the current list of Purchase Orders.
3. System Admin selects a Purchase Order with status "Received".
4. System loads and displays the Purchase Order details.
5. System Admin clicks the "Pay" button.
6. System displays the payment form (amount pre-populated from the Purchase Order total).
7. System Admin selects the payment method and enters the payment date.
8. System Admin submits the form.
9. System updates the Purchase Order's status to "Paid" in the database.
10. System persists the new Payment record linked to the Purchase Order.
11. System displays a success confirmation message.
12. The use case concludes successfully.

## 3. Notes
* Payment method is captured as a simple selection (e.g., bank transfer, cash, cheque). No method-specific sub-flow is performed in the MVP.
* Full payment only. Partial payments are not supported in the MVP.
* Required form fields are enforced at the UI level, so no further validation step is needed.
