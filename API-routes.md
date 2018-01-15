here are our api routes:


### /api/products

_GET_ /api/products
* returns all products

_GET_ /api/products/:productId
* returns all info about a specific product

moved to admin:
``_POST_ /api/products``
``* takes an object full of product information ``
``* creates a new instance on the products model``

`_PUT_ /api/products/:productId`
`* takes object with updated product info`
`* updates the product with the id`

`_DELETE_ /api/products/:productId`
`* deletes the product with that id`




### /api/users
_GET_ /api/users
 - returns all users

_POST_ /api/users
 - takes an object full of NEW user information 
 - creates a new instance on the users model

MOVED TO ADMIN
`_PUT_ /api/users/:userId`
 `- takes object with updated user info`
 `- updates the user with that id`
 `- this might include deactivating the user, which is kind of like deleting them`


### /api/orders
moved to admin
`_GET_ /api/orders`
 `- returns all orders`
 `- only available to admins`

_GET_ /api/orders/user/:userId
 - returns all orders for a specific user

_GET_ /api/orders/user/:userId/cart
 - returns all orders for a specific user
 - only returns non-ordered orders

_GET_ /api/orders/:orderId
 - gets all information for a specific order
 - unless admin: only a user who owns that order can see this

_POST_ /api/orders
 - takes an object full of order information 
 - creates a new instance on the orders model

_PUT_ /api/orders/:orderId
 - takes object with updated order info
 - editing order status
 - editing purchase time



### /api/orderItems
_POST_ /api/orderItems/order/:orderId
 - takes object with updated order info
 - used when you update items in a cart
 - send order item id and quantity

_PUT_ /api/orderItems/:orderItemId
 - updates order items within a specific instance on the orderItems model
 - used when you update items in a cart

_DELETE_ /api/orderItems/:orderItemId/order/:orderId
 - removes order items from the orderItems model




### /api/reviews
_GET_ /api/reviews
* returns all reviews

_GET_ /api/reviews/products/:productId
* returns all reviews about a specific product

_POST_ /api/reviews
* takes an object full of review information 
* creates a new instance on the review model

moved to admin
`_DELETE_ /api/reviews/:reviewId`
`* deletes the review with that id`



### /api/categories
_GET_ /api/categories
* returns all categories


moved to admin
`_POST_ /api/categories`
`* takes an object full of category information `
`* creates a new instance on the categories model`



### /api/prodCat
_POST_ /api/prodCat
* adds a new instance on prod_cat
* happens when an admin adds a new category to a product



### ADMIN ONLY ROUTES
_GET_ /api/admin/orders

_POST_ /api/admin/categories

_POST_ /api/admin/products

_PUT_ /api/admin/products/:productId

_DELETE_ /api/admin/products/:productId