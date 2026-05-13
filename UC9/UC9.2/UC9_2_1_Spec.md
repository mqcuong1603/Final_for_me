# Use Case Specification: UC-9.2.1 Create Purchase Order

## 1. General Information
* **Use Case Name:** Create Purchase Order
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.2 Manage Purchase Orders (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To raise a new Purchase Order against an active supplier, listing the ingredients and quantities to be procured for the central warehouse, so that the supplier can be notified, goods can later be received, and payment can be issued.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage Purchase Orders.
    * At least one active supplier exists in the database (UC-9.1.1).
    * At least one active ingredient exists in the database (UC-7.1.1).
* **Post-Conditions:**
    * A new Purchase Order record (header + line items) is persisted in the central database with status "Pending".
    * The Purchase Order is available for receiving (UC-9.2.2) and cancellation (UC-9.2.4).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Purchase Orders module from the administration menu.
2. System loads and displays the current list of Purchase Orders.
3. System Admin clicks the "Create" button.
4. System displays the new Purchase Order form.
5. System Admin selects a Supplier from the supplier dropdown.
6. System Admin adds a line item by selecting an ingredient and specifying its quantity and unit price.
7. System Admin decides whether to add another line item:
    * If yes, the flow loops back to Step 6.
    * If no, the flow continues to Step 8.
8. System Admin submits the form.
9. System validates the input.
10. System persists the new Purchase Order record (header + all line items) in the database with status "Pending".
11. System displays a success confirmation message.
12. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 9 of the Basic Flow, the system detects invalid input (e.g., no supplier selected, no line items, duplicate ingredient lines, negative quantity, negative unit price).
1. System displays an error message highlighting the invalid fields or lines.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 8 of the Basic Flow (System Admin re-submits the form).
