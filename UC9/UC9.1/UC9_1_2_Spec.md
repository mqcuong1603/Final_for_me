# Use Case Specification: UC-9.1.2 Edit Supplier

## 1. General Information
* **Use Case Name:** Edit Supplier
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.1 Manage Suppliers (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update the details of an existing supplier (e.g., correcting a phone number, changing the contact person, updating the address) so that procurement records remain accurate.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage suppliers.
    * At least one supplier record exists in the database.
* **Post-Conditions:**
    * The selected Supplier record is updated in the central database with the new values.
    * Any future Purchase Orders referencing this supplier will use the updated information.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Suppliers module from the administration menu.
2. System loads and displays the current list of active suppliers.
3. System Admin selects the supplier record to edit.
4. System loads the existing supplier data from the database.
5. System displays the edit form pre-populated with the current values.
6. System Admin modifies the desired fields (supplier name, contact person, phone, email, address, etc.).
7. System Admin submits the form.
8. System validates the input.
9. System updates the supplier record in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., name conflict with another supplier, invalid email format, invalid contact phone).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
