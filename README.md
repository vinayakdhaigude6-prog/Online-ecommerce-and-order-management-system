# Project name
#  Online-ecommerce-and-order-management-system

## Introduction 
The online ecommerce and order management system is a web base application where customer to their shopping cart make payment and track their order 
## Stakeholders
customer 
product owner
admin
seller
## User stories
|ID| User Story|

|US-01|  As a customer ,I want to search and filter product , so that I can easily find the products I need.|
|US-02| As a customer, I want to add and remove item from my shopping cart, so that I can manage my order before check out.|
|US-03| As a customer, I want to make secure online payment, so that I can complete my purchase safely.|
|US-04| As a customer, I want track my order, so that I can know the current delivery status.|
|US-05| As a store admin, I want to add, edit, and delete product listings, so that I can manage the product catalog.|
|US-06| As a store admin, I want to receive low-stock alerts, so that I can restock product on time.|
|US-07| As a Customer, I want to give product rating and review, so that I can share my shopping experience with others.|
|US-08| As a customer, I want to request return and refunds within 7 days of delivery, so that I can get a refund for defective products.|

## 1. Acceptance Criteria (Given, When, Then)
### US-01: Search and Filter Products
**Given:** A customer is on the homepage.
**When:** The customer enters a product name in the search box.
**Then:** The system display matching products.

### US-02:Shopping Cart Management.
**Given:** A customer is viewing an available product.
**When:** The customer clicks the Add to cart button.
**Then:** The product is added to the shopping cart and the cart count is updated.

### US-03:Secure Online Payment 
**Given:** A customer has added products to the cart.
**When:** The customer select a payment method and completes the payment.
**Then:** The system confirms the order and generates an Order ID.

### US-04: Order Tracking
**Given:** A customer has successfully places an order.
**When:** The customer opens the My order page.
**Then:** The system display the current order status and expected delivery date.

### US-05: Manage Product Listings
**Given:** A Store Admin is logged into the Admin Dashboard.
**When:** The admin adds a new product with valid details.
**Then:** The product is saves and displayed in the product catalog.

### US-06:Low Stock Alerts
**Given:** A product has a minimum stock limit of 5 units.
**When:** The product stock becomes less than 5 units.
**then:** The system spends a low-stock notification to the store admin.

### US-07:Product Rating and Reviews
**Given:** A customer has purchased and received a product.
**When:** The customer submits a rating and review.
**Then:** The system saves and displays the review.

## 2. Definition of Ready(DOR)

-Descript Ance is cleared
-Descript Ance criteria are defined.
-dependencies are identified.
-Story is prioritized.

## 3. Definition of Done (DOD)

-Coding is complete.
-Code is reviewed.
-Unit testing is completed.
-Quality testing is passed.
-Documentation is updated.
-Feature is deployed to staging.
-
