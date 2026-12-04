# BUSINESS

## Customers journey (3 phases):

There are 3 perspectives: Buyer vs Vendor vs Logistics that might be considered when developing.

### Pre Ordering
 - Local stores availability - differentiator from other
### Order wait
 - Real time tracking
 - Maximum of 45 minutes until order is delivered.
### After Order Received
 - Feedback availability

# TECHNICAL
## ARCHITECTURE

Controller -> Service -> SeedData (Mocked data, no actual DB)

-> Services have no error flows. No null guards guards to manage inexistent data ("TypeError: Cannot read properties of null" is being thrown)
-> Lack of error handlers in general. Good candidate for a 1st refactoring.

### Refactoring Opportunities:
 - Implement handlers and null guards 
 - Implement endpoints to insert users / products
 - Reorganize dependencies of cart/inventory
 - Renaming unclear properties


### Inventory Health
Statement:
We need to know what is the inventory level of a product at a store
Might be good to setup indicator thresholds to know whether inventory is healthy or not (HEALTHY / UNHEALTHY )?
We may need to segment the inventory by product of a store. Same product in different stores have different health

Asumptions:
Maybe it is 

Facts:
 -> Inventory should be live, it means quick retrieval/update. Setup a baseline of 100ms

Questions:

 -> At what moment does the inventory gets subtracted? On add to cart / ordered / delivered ?
 -> What are relevant statuses of the inventory?
 -> Who will this be available (which lens is it for at first and what should change)?
 -> Security constraints: should this info relevant for the buyer?

