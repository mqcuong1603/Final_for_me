# Use Case Specification: UC-7.1.1 Add Ingredient

## 1. General Information
* **Use Case Name:** Add Ingredient
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.1 Manage Ingredients (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To register a new raw ingredient (e.g., flour, pâté, lettuce) into the centralized product catalog so that it can later be referenced by recipes and tracked in branch inventories.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
* **Post-Conditions:**
    * A new Ingredient record is persisted in the central database with status "Active".
    * The new ingredient becomes available for selection when authoring recipes (UC-7.3.1, UC-7.3.2).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Ingredients module from the product catalog menu.
2. System loads and displays the current list of active ingredients.
3. System Admin clicks the "Add" button.
4. System displays the new ingredient form.
5. System Admin enters the ingredient details (name, unit of measurement, default supplier, baseline cost, etc.).
6. System Admin submits the form.
7. System validates the input.
8. System persists the new ingredient record in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 7 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate ingredient name, invalid unit of measurement).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 6 of the Basic Flow (System Admin re-submits the form).
