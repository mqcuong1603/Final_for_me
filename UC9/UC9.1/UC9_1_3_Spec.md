# Use Case Specification: UC-9.1.3 Archive Supplier

## 1. General Information
* **Use Case Name:** Archive Supplier
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.1 Manage Suppliers (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To soft-delete a supplier that is no longer in use (e.g., a vendor the bakery has stopped working with) so that the supplier is hidden from the active list and cannot be selected on new Purchase Orders, while preserving historical procurement records.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage suppliers.
    * At least one supplier record exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Supplier record's status is updated to "Archived" in the central database.
    * The supplier no longer appears in the active suppliers list and is not available for selection on new Purchase Orders.
    * Historical Purchase Orders that reference this supplier remain intact.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Suppliers module from the administration menu.
2. System loads and displays the current list of active suppliers.
3. System Admin clicks the "Archive" action on the supplier record to be archived.
4. System displays a confirmation dialog.
5. System Admin confirms the archive action.
6. System checks whether the supplier is referenced by any Pending Purchase Orders.
7. System verifies that no Pending Purchase Orders reference this supplier.
8. System updates the supplier record's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Cancel Confirmation
**Trigger:** At Step 5 of the Basic Flow, the System Admin decides not to proceed with the archive action and clicks "Cancel" on the confirmation dialog.
1. System closes the confirmation dialog without making any changes.
2. The use case terminates.

## 4. Alternative Flow 2: Supplier In Use by Pending Purchase Orders
**Trigger:** At Step 7 of the Basic Flow, the system detects that the supplier is referenced by one or more Pending Purchase Orders.
1. System displays a "Cannot archive" message explaining that the supplier is still in use on open Purchase Orders.
2. The use case terminates without changing the supplier's status.
