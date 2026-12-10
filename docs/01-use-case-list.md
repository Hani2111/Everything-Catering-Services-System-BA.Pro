# 01. Use Case List (29 events)

The list follows the event decomposition technique. Each row gives the event type, use case name, a brief description and, for external events, the actor. Two use cases were identified through CRUD analysis (a missing *delete* function), marked **D**.

| No. | Event type | Use case | Brief description | Actor | CRUD |
|---|---|---|---|---|---|
| 1 | External | Register account | Caterer creates an account by providing their business details, location, and service information. | Caterer |  |
| 2 | State | Verify caterer | Caterer is verified when providing additional information such as ABN, business name, logo, and proof of current Public Liability or Professional Indemnity insurance |  |  |
| 3 | External | Add “On-Time Guarantee” option | Caterer adds On-Time Guarantee option on the profile, which means that they guarantee to provide the service on time. Otherwise, caterers will reimburse the customer $80 if they are more than half an hour after the scheduled time. | Caterer |  |
| 4 | External | Present reviews | Caterer presents reviews from previous satisfied customers and their average rating on their profiles. | Caterer |  |
| 5 | External | Purchase credit | Caterer purchases “credit” to respond to job requests from customers | Caterer |  |
| 6 | State | Record transaction | Transaction of credit payment is recorded. |  |  |
| 7 | External | Submit job request | Customer fills out a form providing the type of event (buffet, dinner party, food truck, cocktail party, etc.), broad type of cuisine (Australian, French, Chinese, Mexican, Indian, etc.), number of people to be catered for, budget per person, service required (delivery only, wait staff, bar staff, etc.), date of event, and any further instructions. | Customer |  |
| 8 | State | Create account | An account is created when customer submit the first job request |  |  |
| 9 | State | Match the request with caterers | The request will be matched with three caterers who provide related services that best match the customer’s requirements. |  |  |
| 10 | State | Send request opening notification | Three best matching caterers are notified via email that there is an open request for a quotation. |  |  |
| 11 | External | Respond request | Caterer responds by submitting a quote to ECSS, including the estimated cost, a flag indicating whether further information is required for a complete quote, and any comments. | Caterer |  |
| 12 | State | Send submitted quotes notification | Customer receives an email notification that a quote has been submitted. |  |  |
| 13 | External | Browse profile | Customer browses caterers’ profiles and views related information, such as reviews, to make the final decision | Customer |  |
| 14 | External | Select caterer | Once customers make the final decision and select specific caterers, they can go to ECSS and click the “hired” option for quotes selected. | Customer |  |
| 15 | State | Send unsuccessful notification | Caterers receive an e-mail that their quote was unsuccessful once there is a Caterer has been chosen. |  |  |
| 16 | State | Send closure of requests notification | If no quotes are received within 48 hours of posting the job request, the customer is notified, and the request is closed. |  |  |
| 17 | External | Cancel request | A customer may decide to cancel the job request any time before making the final decision. | Customer |  |
| 18 | External | Leave rating | After the catering job is completed, the customer can leave their rating (from 1 to 5 stars) | Customer |  |
| 19 | External | Leave review | After the catering job is completed, the customer can leave their related reviews | Customer |  |
| 20 | State | Display feedback | Rating and reviews will be added to caterers’ profiles and become available to other customers. |  |  |
| 21 | External | Track job request status | Customer uses the email to access the account and view the status of their job requests. | Customer |  |
| 22 | State | Send low credit balance notification | Caterer is notified about low credit balance. |  |  |
| 23 | State | Send credit expiry reminder | Caterer is notified about credit expiry. |  |  |
| 24 | State | Send run out of credit notification | Caterer is notified if they have run out of credit |  |  |
| 25 | Temporal | Generate successful booking report | Report of successful booking is generated monthly |  |  |
| 26 | Temporal | Generate average customer satisfaction report | Average customer satisfaction report is weekly generated. |  |  |
| 27 | Temporal | Generate credit revenue report | Revenue from credits purchased by caterer report is monthly generated |  |  |
| 28 | External | Delete Review | Customer deletes the submitted review from the caterer’s profile. | Customer | D |
| 29 | State | Delete expired Credits | Credits from a caterer’s account are deleted when they expire after four months. |  | D |

**Summary:** 13 external, 13 state and 3 temporal events.

## Improvements (BA review)

- **Possible missing use cases from the scenario:** customer marks all quotes as unsuccessful; customer views a submitted quote; caterer edits their profile; report of the percentage of quotes that led to a booking (check that "Generate successful booking report" covers it).
- **CRUD check:** "Delete expired credits" (29) is implied by the four-month expiry rule in the case, so it may not count as identified *via* CRUD. "Delete review" (28) is a stronger CRUD example. Consider adding "Update caterer profile" or "Update job request" as further CRUD-derived cases.
- **Assumptions** were not stated in the submission; list them (for example, whether a caterer can respond after the 48-hour window).
