here are our api routes:


### /api/products

**GET /api/products** 
* returns all products

**GET /api/products/:productId**
* returns all info about a specific product

**POST/api/products**
* takes an object full of product information 
* creates a new instance on the products model

**PUT /api/products/:productId**
* takes object with updated product info
* updates the product with the id

**DELETE: /api/products/:productId**
* deletes the product with that id




### /api/users
**GET /api/users**
 - returns all users

**POST /api/users**
 - takes an object full of NEW user information 
 - creates a new instance on the users model

**PUT /api/users/:userId**
 - takes object with updated user info
 - updates the user with that id
 - this might include deactivating the user, which is kind of like deleting them


### /api/orders
**GET /api/orders**
 - returns all orders
 - only available to admins

**GET: /api/orders/user/:userId**
 - returns all orders for a specific user

**GET: /api/orders/:orderId**
 - gets all information for a specific order
 - unless admin: only a user who owns that order can see this

**POST /api/orders**
 - takes an object full of order information 
 - creates a new instance on the orders model

**PUT /api/orders/:orderId**
 - takes object with updated order info
 - only really editing order status
 - also editing purchase time



### /api/reviews
**GET /api/reviews** 
* returns all reviews

**GET /api/reviews/products/:productId**
* returns all reviews about a specific product

**POST/api/reviews**
* takes an object full of review information 
* creates a new instance on the review model

**DELETE: /api/reviews/:reviewId**
* deletes the review with that id



### /api/categories
**GET /api/categories** 
* returns all categories

**POST/api/categories**
* takes an object full of category information 
* creates a new instance on the categories model


### /api/cart