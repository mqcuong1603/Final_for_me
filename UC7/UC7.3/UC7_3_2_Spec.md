# Use Case Specification: UC-7.2.2 Edit Finished Product

## 1. General Information
* **Use Case Name:** Edit Finished Product
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-7.2 Manage Finished Products (generalization)
* **Primary Actor:** System Admin
* **Secondary Actors:** None
* **Goal:** To update the details of an existing finished product (e.g., adjusting selling price, swapping the linked recipe, changing the product image) so that the POS catalog and inventory deduction logic remain accurate.
* **Pre-Conditions:**
    * The System Admin is logged into the system with valid credentials.
    * The System Admin has permission to manage the product catalog.
    * At least one finished product record exists in the database.
* **Post-Conditions:**
    * The selected Finished Product record is updated in the central database with the new values.
    * The product remains linked to a valid recipe (existing or newly selected).
    * Subsequent POS transactions reflect the updated product details.

## 2. Basic Flow (The Happy Path)
1. System Admin opens the Finished Products module from the product catalog menu.
2. System loads and displays the current list of active finished products.
3. System Admin selects the finished product record to edit.
4. System loads the existing product data from the database.
5. System displays the edit form pre-populated with the current values, including the currently linked recipe.
6. System Admin modifies the desired fields (name, SKU, selling price, category, image, etc.).
7. System Admin selects a Recipe to link to the product (either keeps the existing one or chooses a different recipe).
8. System Admin submits the form.
9. System validates the input.
10. System updates the finished product record in the database.
11. System displays a success confirmation message.
12. The use case concludes successfully.

## 3. Alternative Flow 1: Validation Failure
**Trigger:** At Step 9 of the Basic Flow, the system detects invalid input (e.g., SKU conflict with another product, invalid price, recipe selection cleared without replacement).
1. System displays an error message highlighting the invalid fields.
2. System Admin reviews and fixes the input.
3. The flow loops back to Step 8 of the Basic Flow (System Admin re-submits the form).
