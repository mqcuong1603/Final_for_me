# Use Case Specification: UC-01 Manage Orders (MVP Version)

## 1. General Information
* **Use Case Name:** Manage Orders
* **Primary Actor:** Cashier
* **Secondary Actor:** Customer
* **Goal:** To efficiently capture a customer's requested items, verify inventory availability, calculate totals, and finalize the digital basket for payment.
* **Pre-Conditions:**
    * The Cashier is successfully logged into the POS system.
    * The product catalog and daily inventory levels are loaded into the system.
* **Post-Conditions:**
    * A finalized Order record is saved in the database.
    * The system transitions to the payment processing module.

## 2. Basic Flow (The Happy Path)
1. Customer states their initial order (Place Order).
2. Cashier initiates the transaction by clicking "New Order".
3. Cashier enters the item into the POS (Select product).
4. System queries the database to Check Stock.
5. System verifies that inventory is greater than zero and proceeds to Add to basket.
6. System updates the pricing and performs Calculate total.
7. Cashier prompts the customer to Ask for more items.
8. Customer declines to add anything else.
9. Customer proceeds to Confirm order (Reviewing the total).
10. Customer agrees to proceed to payment (Decision: Yes).
11. Cashier executes Confirm basket.
12. System writes the data to the database (Save Order).
13. System moves the workflow to Trigger payment.

## 3. Alternative Flow 1: Adding Multiple Items (The Order Loop)
**Trigger:** At Step 8 of the Basic Flow, the Customer decides they want additional items.
1. Customer requests another product (Provide new item).
2. The flow routes directly back to Step 3 of the Basic Flow (Cashier performs Select product), bypassing the "New Order" creation to keep the item in the same basket.

## 4. Alternative Flow 2: Item Out of Stock
**Trigger:** At Step 4 of the Basic Flow, the System detects that the requested item has an inventory of zero.
1. System blocks the addition and alerts the UI (Show "Out of Stock").
2. Cashier informs the customer and offers a backup pastry or drink (Suggest alternatives).
3. Cashier transitions to Ask for more items (prompting the customer to either accept the alternative or pick something else).
4. The flow rejoins the main decision loop where the Customer decides to provide a new item (Alternative Flow 1) or finish the order.

## 5. Exception Flow: Voiding the Transaction
**Trigger:** At Step 10 of the Basic Flow, the Customer decides to cancel the purchase entirely (Decision: No).
1. Cashier executes Cancel basket on the POS interface.
2. The system clears the digital session and releases any held data.
3. The use case terminates.
