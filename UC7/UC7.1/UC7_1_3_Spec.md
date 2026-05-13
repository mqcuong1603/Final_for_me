# Use Case Specification: UC-7.1.3 Archive Ingredient

## 1. General Information
* **Use Case Name:** Archive Ingredient
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.1 Manage Ingredients (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To deactivate an ingredient that is no longer used (e.g., a discontinued spread, a seasonal vegetable removed from the menu) so that it no longer appears in active selection lists, while preserving its historical record for reporting and auditing purposes.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * The target Ingredient record exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Ingredient record's status transitions to "Archived" in the database.
    * The archived ingredient no longer appears in active dropdowns when authoring or editing recipes.
    * Historical records (past recipes, past inventory transactions) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Ingredients module from the product catalog menu.
2. System loads and displays the current list of active ingredients.
3. System Admin clicks the "Archive" action on the target ingredient row.
4. System displays a confirmation dialog asking the System Admin to confirm the archive action.
5. System Admin confirms the archive action.
6. System checks whether the ingredient is currently referenced by any active recipes.
7. System verifies that no active recipes reference this ingredient.
8. System updates the ingredient's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Ingredient In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the ingredient is still referenced by one or more active recipes.
1. System blocks the archive action.
2. System displays a "Cannot archive — ingredient is in use" message, optionally listing the active recipes that depend on this ingredient.
3. The activity flow ends without modifying the ingredient record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the System Admin declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the ingredient record.
