# Use Case Specification: UC-7.3.3 Archive Recipe

## 1. General Information
* **Use Case Name:** Archive Recipe
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.3 Manage Recipes (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To deactivate a recipe that is no longer in use (e.g., a retired formulation, an obsolete variant) so that it no longer appears in active selection lists when authoring finished products, while preserving its historical record for traceability.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * The target Recipe record exists in the database with status "Active".
* **Post-Conditions:**
    * The selected Recipe record's status transitions to "Archived" in the database.
    * The archived recipe no longer appears in active dropdowns when adding or editing finished products.
    * Historical records (past finished products and orders that referenced this recipe) remain intact and traceable.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Recipes module from the product catalog menu.
2. System loads and displays the current list of active recipes.
3. System Admin clicks the "Archive" action on the target recipe row.
4. System displays a confirmation dialog asking the System Admin to confirm the archive action.
5. System Admin confirms the archive action.
6. System checks whether the recipe is currently referenced by any active finished products.
7. System verifies that no active finished products reference this recipe.
8. System updates the recipe's status to "Archived" in the database.
9. System displays a success confirmation message.
10. The use case concludes successfully.

## 3. Alternative Flow 1: Recipe In Use
**Trigger:** At Step 7 of the Basic Flow, the system detects that the recipe is still referenced by one or more active finished products.
1. System blocks the archive action.
2. System displays a "Cannot archive — recipe is in use" message, optionally listing the active finished products that depend on this recipe.
3. The activity flow ends without modifying the recipe record.

## 4. Alternative Flow 2: Cancel Archive
**Trigger:** At Step 5 of the Basic Flow, the System Admin declines the confirmation dialog.
1. System closes the confirmation dialog.
2. The activity flow ends without modifying the recipe record.
