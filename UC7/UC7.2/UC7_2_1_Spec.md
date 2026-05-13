# Use Case Specification: UC-7.3.1 Add Recipe

## 1. General Information
* **Use Case Name:** Add Recipe
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.3 Manage Recipes (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To define a new recipe (Bill of Materials) that specifies which raw ingredients and quantities are required to produce one unit of a finished product. The recipe drives automatic inventory deduction when finished products are sold at the POS.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * At least one active ingredient exists in the database that can be added as a recipe line.
* **Post-Conditions:**
    * A new Recipe record (header + ingredient lines) is persisted in the central database with status "Active".
    * The recipe becomes available for selection when adding or editing finished products (UC-7.2.1, UC-7.2.2).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Recipes module from the product catalog menu.
2. System loads and displays the current list of active recipes.
3. System Admin clicks the "Add" button.
4. System displays the new recipe form.
5. System Admin enters the recipe header information (recipe name, yield/output quantity, etc.).
6. System Admin adds an ingredient line by selecting an ingredient and specifying its required quantity and unit of measurement.
7. System Admin decides whether to add another ingredient line:
    * If yes, the flow loops back to Step 6.
    * If no, the flow continues to Step 8.
8. System Admin submits the form.
9. System validates the input.
10. System persists the new recipe record (header + all ingredient lines) in the database.
11. System displays a success confirmation message.
12. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 9 of the Basic Flow, the system detects invalid input (e.g., missing recipe name, no ingredient lines, duplicate ingredient lines, negative quantity, archived ingredient referenced).
1. System displays an error message highlighting the invalid fields or lines.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 8 of the Basic Flow (System Admin re-submits the form).
