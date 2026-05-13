# Use Case Specification: UC-7.3.2 Edit Recipe

## 1. General Information
* **Use Case Name:** Edit Recipe
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.3 Manage Recipes (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update an existing recipe — adjusting the header information (e.g., recipe name, yield) and/or modifying the ingredient lines (changing quantities, adding new lines, removing lines) — so that inventory deduction continues to reflect accurate Bill of Materials when finished products are sold.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * At least one recipe record exists in the database.
* **Post-Conditions:**
    * The selected Recipe record (header and ingredient lines) is updated in the central database.
    * Subsequent POS transactions for finished products linked to this recipe deduct inventory based on the updated Bill of Materials.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Recipes module from the product catalog menu.
2. System loads and displays the current list of active recipes.
3. System Admin selects the recipe record to edit.
4. System loads the existing recipe data (header + all ingredient lines) from the database.
5. System displays the edit form pre-populated with the current values.
6. System Admin modifies the recipe header and/or ingredient lines as needed (adjusting quantities, adding new lines, removing existing lines).
7. System Admin submits the form.
8. System validates the input.
9. System updates the recipe record (header and ingredient lines) in the database.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., recipe name conflict, no remaining ingredient lines, duplicate ingredient lines, negative quantity, archived ingredient referenced).
1. System displays an error message highlighting the invalid fields or lines.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
