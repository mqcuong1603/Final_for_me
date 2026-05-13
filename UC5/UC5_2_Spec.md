# Use Case Specification: UC-5.2 Confirm Delivery Stock

## 1. General Information
* **Use Case Name:** Confirm Delivery Stock
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-5 Manage Stock Distributions (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To record that the goods listed on an Approved Stock Request have physically arrived at the branch, transitioning the Stock Request to "Delivered" and adding the delivered quantities to the branch's local inventory ledger.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage stock distributions for their branch.
    * A Stock Request exists with status "Approved" (UC-9.3).
    * The goods listed on the Stock Request have physically arrived at the branch in full.
* **Post-Conditions:**
    * The Stock Request status is updated to "Delivered" in the central database.
    * The branch's local inventory ledger is increased by the delivered quantities for each line item.

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Stock Requests module.
2. System loads and displays the current list of stock requests for the branch.
3. Branch Manager selects a Stock Request with status "Approved".
4. System loads and displays the Stock Request details (line items, requested quantities).
5. Branch Manager clicks the "Confirm Delivery" button.
6. System displays the delivery confirmation form.
7. Branch Manager ticks the "Confirm delivery" checkbox and submits the form.
8. System updates the Stock Request status to "Delivered" in the database.
9. System updates the branch's local inventory ledger by adding the delivered quantities for each line item.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Notes
* This use case assumes full delivery only. Partial deliveries are not supported in the MVP.
* Central warehouse inventory was already decreased at the approval stage (UC-9.3), so no further central inventory change occurs here.
* The "Confirm delivery" checkbox is required for the form to be submittable, so no further validation step is needed.
