# Use Case Specification: UC-7.2.1 Add Finished Product

## 1. General Information
* **Use Case Name:** Add Finished Product
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.2 Manage Finished Products (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To register a new sellable finished product (e.g., Bánh Mì Pâté, Croissant, Iced Coffee) into the centralized catalog, linking it to an existing recipe so that inventory deduction and pricing work correctly when the product is sold at the POS.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * At least one active recipe exists in the database that can be linked to the new finished product.
* **Post-Conditions:**
    * A new Finished Product record is persisted in the central database with status "Active".
    * The finished product is linked to a valid Recipe.
    * The product becomes available for selection on the POS during order capture (UC-01).

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Finished Products module from the product catalog menu.
2. System loads and displays the current list of active finished products.
3. System Admin clicks the "Add" button.
4. System displays the new finished product form.
5. System Admin enters the product details (name, SKU, selling price, category, image, etc.).
6. System Admin selects an existing Recipe from the recipe dropdown to link to the product.
7. System Admin submits the form.
8. System validates the input.
9. System persists the new finished product record in the database, linked to the selected recipe.
10. System displays a success confirmation message.
11. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 8 of the Basic Flow, the system detects invalid input (e.g., missing required field, duplicate SKU, invalid price, no recipe selected).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 7 of the Basic Flow (System Admin re-submits the form).
