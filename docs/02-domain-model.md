# 02. Domain Model (Class Diagram)

![Domain model class diagram](../images/domain-model-class-diagram.png)

## What the model shows

| Class | Purpose | Key attributes |
|-------|---------|----------------|
| Customer | Person requesting catering | customerID, name, email, accountStatus, phone, address |
| JobRequest | The event requirements a customer submits | eventType, cuisine type, numberOfPeople, budget per person, serviceType, eventDay, further instructions, status |
| Quote | A caterer's response to a request | quoteID, status |
| Caterer | Catering business on the platform | catererID, businessName, description, location, websiteURL, email, creditBalance |
| Transaction | A credit purchase | transactionID, amount, paymentMethod, paymentDate |
| Review | Customer's rating and comment | reviewID, rating, comment, reviewDate |
| requestMatching (association class) | Links a job request to up to three matched caterers | matchID, matchDate, matchPercentage |
| verifiedCaterer, On-TimeGuaranteeCaterer | Specialised caterers | ABN, insurance proof, business logo; on-time guarantee option |

Key multiplicities: a customer has many job requests; a job request receives many quotes; a caterer submits many quotes and makes many credit transactions; a job request is matched with at most three caterers.

## Improvements (BA review)

- **Generalisation arrows point the wrong way.** In UML the hollow triangle belongs at the superclass (Caterer), not at the subclasses.
- Because one caterer can be both verified *and* offer the on-time guarantee, attributes or roles may model this better than two subclasses.
- Add a credit class (balance, purchase date, expiry date) to represent the four-month expiry rule.
- Fix names: "Transation", "futherInstructions", "budgetperpeople"; use one naming style (camelCase) consistently.
- Add a diagram title and legend.
