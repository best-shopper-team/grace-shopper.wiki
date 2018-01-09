here are our api routes:


### /api/products

_GET /api/products_
* returns all products

_GET /api/products/:productId_
* returns all info about a specific product

_POST/api/products_
* takes an object full of product information 
* creates a new instance on the products model

_PUT /api/products/:productId_
* takes object with updated product info
* updates the product with the id

_DELETE: /api/products/:productId_
* deletes the product with that id




### /api/users
_GET /api/users_
 - returns all users

_POST /api/users_
 - takes an object full of NEW user information 
 - creates a new instance on the users model

_PUT /api/users/:userId_
 - takes object with updated user info
 - updates the user with that id
 - this might include deactivating the user, which is kind of like deleting them


### /api/orders
_GET /api/orders_
 - returns all orders
 - only available to admins

_GET: /api/orders/user/:userId_
 - returns all orders for a specific user

_GET: /api/orders/:orderId_
 - gets all information for a specific order
 - unless admin: only a user who owns that order can see this

_POST /api/orders_
 - takes an object full of order information 
 - creates a new instance on the orders model

_PUT /api/orders/:orderId_
 - takes object with updated order info
 - only really editing order status
 - also editing purchase time



### /api/reviews
_GET /api/reviews_ 
* returns all reviews

_GET /api/reviews/products/:productId_
* returns all reviews about a specific product

_POST/api/reviews_
* takes an object full of review information 
* creates a new instance on the review model

_DELETE: /api/reviews/:reviewId_
* deletes the review with that id



### /api/categories
_GET /api/categories_
* returns all categories

_POST/api/categories_
* takes an object full of category information 
* creates a new instance on the categories model


### /api/cart