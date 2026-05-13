# Use Case Specification: UC-9.1.1 Add Supplier

## 1. General Information
* **Use Case Name:** Add Supplier
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-9.1 Manage Suppliers (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To register a new supplier (e.g., a flour mill, a beverage distributor, a packaging vendor) into the centralized system so that the supplier becomes available for selection when creating purchase orders for the central warehouse.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage suppliers.
* **Post-Conditions:**
    * A new Supplier record is persisted in the central database with status "Active".
    * The new supplier becomes available for selection when creating Purchase Orders (UC-9.2.1).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Suppliers module from the administration menu.
2. System loads and displays the current list of active suppliers.
3. System Admin clicks the "Add" button.
4. System displays the new supplier form.
5. System Admin enters the supplier details (supplier name, contact person, phone, email, address, etc.).
6. System Admin submits the form.
7. System validates the input.
8. System persists the new supplier record in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate supplier name, invalid email format, invalid contact phone).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (System Admin re-submits the form).
