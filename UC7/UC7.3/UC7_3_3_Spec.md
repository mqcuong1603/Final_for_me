# Use Case Specification: UC-7.2.3 Archive Finished Product

## 1. General Information
* **Use Case Name:** Archive Finished Product
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.2 Manage Finished Products (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To deactivate a finished product that is no longer offered for sale (e.g., a discontinued seasonal sandwich, a retired beverage) so that it no longer appears on the POS catalog, while preserving its historical sales record for reporting and auditing purposes.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * The target Finished Product record exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Finished Product record's status transitions to "Archived" in the database.
    * The archived product no longer appears in the POS catalog for new orders.
    * Historical records (past orders containing this product) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Finished Products module from the product catalog menu.
2. System loads and displays the current list of active finished products.
3. System Admin clicks the "Archive" action on the target product row.
4. System displays a confirmation dialog asking the System Admin to confirm the archive action.
5. System Admin confirms the archive action.
6. System checks whether the product has any pending or in-progress orders.
7. System verifies that no active orders reference this product.
8. System updates the product's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Product In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the product is referenced by one or more pending or in-progress orders.
1. System blocks the archive action.
2. System displays a "Cannot archive — product is in use" message, optionally listing the active orders that depend on this product.
3. The activity flow ends without modifying the product record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the System Admin declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the product record.
