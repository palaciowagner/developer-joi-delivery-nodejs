# BUSINESS

## Customers journey (3 phases):

There are 3 perspectives: Buyer vs Vendor vs Logistics that might be considered when developing.

### Pre Ordering
 - Local stores availability - differentiator from other delivery apps
 - 
### Order wait
 - Real time tracking
 - Maximum of 45 minutes until order is delivered.
 - 
### After Order Received
 - Feedback availability
 - Rating system for stores and delivery partners

# TECHNICAL
Controller -> Service -> SeedData (Mocked data, no actual DB)

-> Services have no error flows. No null guards guards to manage inexistent data ("TypeError: Cannot read properties of null" is being thrown)
-> Lack of error handlers in general. Good candidate for a 1st refactoring.

2 Endpoints available:
 - Add Product to Cart (POST /cart/product)
 - View Cart (GET /cart/view?userId=user101)
 - Inventory Health (GET /inventory/health?storeid=<storeid>)

### Refactoring Opportunities:
 - Implement handlers and null guards 
 - Implement endpoints to insert users / products
 - Reorganize dependencies of cart/inventory
 - Better REST API design following OpenAPI spec (e.g. POST /cart/product should be POST /cart/:cartId/product), for example, and return the cart in the response instead of just a message.
 - Renaming unclear properties (e.g. product.mrp)
 - Implement a proper DB (MongoDB, Postgres, etc) instead of using in-memory data structures.
 - Concurrency issues: if multiple users are adding products to the same cart, the cart might be overwritten. Implement a proper DB with transactions or locks to avoid this.


### Inventory Health
**Statement:**
We need to know what is the inventory level of a product at a store

**Facts:**
 -> Inventory should be live, it means quick retrieval/update. Setup a baseline of 100ms.
 -> Inventory should be segmented by store and product. Same product in different stores have different health.
 -> Inventory should be available for the buyer to see. It means that the buyer can see whether the product is available or not in a store. It might be good to setup indicator thresholds to know when the product is running low in a store. (e.g. 10% of the stock) - HEALTHY/UNHEALTHY/OUT OF STOCK

**Questions:**
 -> At what moment does the inventory gets subtracted? On add to cart / ordered / delivered ?
 -> What are relevant statuses of the inventory?
 -> Who will this be available (which lens is it for at first and what should change)?
 -> Security constraints: should this info relevant for the buyer?

