# Use Case Specification: UC-5.1 Request Stock

## 1. General Information
* **Use Case Name:** Request Stock
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-5 Manage Stock Distributions (generalization)
* **Primary Actor:** Branch Manager
* **Secondary Actors:** None
* **Goal:** To raise a new Stock Request from a branch to the central warehouse, listing the ingredients and quantities the branch needs to be replenished, so that the System Admin can review and approve the dispatch.
* **Pre-Conditions:**
    * The Branch Manager is logged into the system with valid credentials.
    * The Branch Manager has permission to manage stock distributions for their branch.
    * At least one active ingredient exists in the central catalog (UC-7.1.1).
* **Post-Conditions:**
    * A new Stock Request record (header + line items) is persisted in the central database with status "Pending".
    * The Stock Request is available for approval (UC-9.3) or cancellation (UC-5.3).

## 2. Basic Flow (The Happy Path)
1. Branch Manager opens the Stock Requests module.
2. System loads and displays the current list of stock requests for the branch.
3. Branch Manager clicks the "Create" button.
4. System displays the new stock request form.
5. Branch Manager enters a justification note explaining why the stock is needed.
6. Branch Manager adds a line item by selecting an ingredient and specifying its requested quantity.
7. Branch Manager decides whether to add another line item:
    * If yes, the flow loops back to Step 6.
    * If no, the flow continues to Step 8.
8. Branch Manager submits the form.
9. System validates the input.
10. System persists the new Stock Request record (header + all line items) in the database with status "Pending".
11. System displays a success confirmation message.
12. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 9 of the Basic Flow, the system detects invalid input (e.g., missing justification note, no line items, duplicate ingredient lines, negative quantity).
1. System displays an error message highlighting the invalid fields or lines.
2. Branch Manager reviews and fixes the input.
3. The flow loops back to Step 8 of the Basic Flow (Branch Manager re-submits the form).
