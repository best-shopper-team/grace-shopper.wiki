here are our api routes:


_### /api/products_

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




_### /api/users_
**GET /api/users**
 - returns all users

**POST /api/users**
 - takes an object full of NEW user information 
 - creates a new instance on the users model

**PUT /api/users/:userId**
 - takes object with updated user info
 - updates the user with that id
 - this might include deactivating the user, which is kind of like deleting them


_### /api/orders_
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



_### /api/reviews_


_### /api/categories_


_### /api/cart_