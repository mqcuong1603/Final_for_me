# Use Case Specification: UC-03 Manage Kitchen Orders

## 1. General Information
* **Use Case Name:** Manage Kitchen Orders
* **System:** Quang Trung Bakery Chain Management System
* **Primary Actor:** Kitchen Staff
* **Secondary Actors:** Customer (Physical interaction only)
* **Goal:** To efficiently view, prepare, and fulfill paid orders using the Kitchen Display System (KDS), ensuring the database is updated and the correct customer receives their items.
* **Pre-Conditions:**
    * The "Process Payments" (UC-02) use case has successfully executed.
    * An order with a PAID status has been saved to the database and automatically routed to the KDS subsystem.
* **Post-Conditions:**
    * The order status in the database transitions to COMPLETED (or READY).
    * The specific order ticket is removed from the active KDS queue.
    * The physical items have been successfully handed over to the customer.

## 2. Basic Flow (The Happy Path)
1. System receives the routed order data and adds the ticket to the active queue on the KDS screen.
2. Kitchen Staff views the oldest active ticket (FIFO) on the screen and prepares the requested items (e.g., assembling the Bánh Mì, preparing drinks).
3. Kitchen Staff taps "Complete" on the specific order via the KDS touch interface once the tray is ready.
4. System updates the order status in the database to COMPLETED and visually clears the ticket from the active KDS display.
5. Kitchen Staff calls out the completed order number to the waiting area.
6. Customer approaches the counter and presents their physical receipt.
7. Kitchen Staff verifies that the number on the physical receipt exactly matches the completed order ticket.
8. Kitchen Staff physically hands over the prepared items.
9. Customer receives the order. The workflow for this specific order terminates.

## 3. Alternative Flow 1: Incorrect Receipt Presented
**Trigger:** At Step 7 of the Basic Flow, the Kitchen Staff notices the customer's receipt number does not match the called order number.
1. Kitchen Staff informs the customer that this is not their order and asks them to wait for their number.
2. The flow loops directly back to Step 5 of the Basic Flow, with the Kitchen Staff calling out the completed order number again until the correct customer approaches.
