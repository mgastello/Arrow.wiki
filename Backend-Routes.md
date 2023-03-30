## HTML

* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `POST /api/users` - User sign up

### `session`
* `POST /api/session` - User login
* `DELETE /api/session` - User logout

### `products`
* `GET /api/products` - Returns all products
* `GET /api/products/:id` - Returns a single product

### `cart_items`
* `GET /api/cart_items` - Returns all items in cart
* `POST /api/cart_items` - Add an item to cart
* `DELETE /api/cart_items` - Remove an item from cart

### `reviews`
* `POST /api/products/:product_id/reviews` - Create a product review