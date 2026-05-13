# Use Case Specification: UC-7.1.2 Edit Ingredient

## 1. General Information
* **Use Case Name:** Edit Ingredient
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.1 Manage Ingredients (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update the details of an existing ingredient (e.g., adjusting baseline cost, switching default supplier, correcting unit of measurement) so that recipes and inventory calculations continue to reflect accurate data.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * At least one ingredient record exists in the database.
* **Post-Conditions:**
    * The selected Ingredient record is updated in the central database with the new values.
    * Any active recipes referencing this ingredient continue to function correctly with the updated data.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Ingredients module from the product catalog menu.
2. System loads and displays the current list of active ingredients.
3. System Admin selects the ingredient record to edit.
4. System loads the existing ingredient data from the database.
5. System displays the edit form pre-populated with the current values.
6. System Admin modifies the desired fields (name, unit of measurement, default supplier, baseline cost, etc.).
7. System Admin submits the form.
8. System validates the input.
9. System updates the ingredient record in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., name conflict with another ingredient, invalid unit of measurement, negative cost).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
