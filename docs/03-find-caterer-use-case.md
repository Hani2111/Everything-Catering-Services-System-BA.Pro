# 03. Fully Developed Use Case Description: Find Caterer

| Field | Content |
|-------|---------|
| **Use case name** | Find caterer |
| **Scenario** | Find online caterer |
| **Triggering event** | Customer wants to find a caterer |
| **Brief description** | Customer submits a job request through an online form, then selects the most suitable quote from those received from the three best-matching caterers. |
| **Actors** | Customer, Caterer |
| **Stakeholders** | Customer, caterer, platform administrator, system developer, business owners, payment provider, insurance providers, event planners or coordinators |
| **Preconditions** | A caterer account exists; the caterer has enough credit to quote |
| **Postconditions** | Customer account created and saved; quote IDs created; job request status changed to "hired"; unselected caterers notified their quotes were unsuccessful; credit deducted from each quoting caterer |

## Flow of activities

| Actor | System |
|-------|--------|
| 1. Customer submits a job request by completing the form. | 1.1 Creates an account from the customer's email. 1.2 Matches the request with the three best-fitting caterers. 1.3 Emails the three caterers about the open request. |
| 2. Caterers submit their quotes. | 2.1 Creates a quote ID. 2.2 Emails the customer when quotes are submitted. 2.3 Deducts credit from the caterer's account. |
| 3. Customer selects a caterer by clicking "hired" on the preferred quote. | 3.1 Changes the job request status to "hired". 3.2 Notifies the other caterers their quotes were unsuccessful. |

## Exception conditions

- 1.1: required form information is incomplete
- 2.1: caterer's credit is not enough to submit a quote
- 3.1: customer cancels the job request before hiring
- 3.2: no quotes are submitted within 48 hours

## Improvements (BA review)

- The 48-hour exception occurs after step 1.3, so it belongs with step 2 rather than 3.2; renumber it.
- Add an alternative flow for the customer marking all quotes as unsuccessful.
- Keep postconditions and exceptions free of detail from other use cases (for example the unsuccessful-notification wording).
