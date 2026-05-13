# Use Case Specification: UC-11.2 Logout

## 1. General Information
* **Use Case Name:** Logout
* **System:** Quang Trung Bakery Chain Management System
* **Parent Use Case:** UC-11 Authenticate (generalization)
* **Primary Actor:** User (Cashier, Kitchen Staff, Branch Manager, or System Admin)
* **Secondary Actors:** None
* **Goal:** To end the user's authenticated session in the system so that no further actions can be performed under their identity until they log in again, protecting the account from unauthorized use on a shared device (e.g., a POS terminal, a KDS station, an admin workstation).
* **Pre-Conditions:**
    * The user is currently authenticated (a valid session exists from UC-11.1).
* **Post-Conditions:**
    * The user's session is invalidated and can no longer be used to access any module of the system.
    * The user lands on the Login page.

## 2. Basic Flow (The Happy Path)
1. User clicks the "Logout" button (typically located in the top navigation bar or the user menu, available on every authenticated page).
2. System invalidates the current session.
3. System redirects the user to the Login page.
4. The use case concludes successfully.

## 3. Notes
* Logout has no failure path worth modeling. If the session is already invalid (for example, it expired in another tab), redirecting to the Login page produces the same end state.
* Logout does not require a confirmation dialog. The action is intentional and easily reversible by logging in again.
* Any in-progress unsaved work in other modules (e.g., a draft order in the POS, an unsubmitted shift assignment) is not preserved by this use case. Modules that need to protect unsaved work should warn the user before triggering logout.
