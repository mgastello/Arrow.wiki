# Postgres Database Schema

## `users`

|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many cart_items`
* `has_many favorites`
* `has_many reviews`

## `cart_items`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`user_id`|bigint|not null, foreign key|
|`product_id`|bigint|not null, foreign key|
|`quantity`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id references users`
* `product_id references products`
* index on `user_id`
* index on `product_id`
* `belongs_to user`

## `products`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`name`|string|not null, indexed, unique|
|`price`|float|not null|
|`description`|text|not null|
|`image`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `name, unique: true`
* `has_many reviews`

## `favorites`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`user_id`|bigint|not null, foreign key|
|`product_id`|bigint|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id references users`
* `product_id references products`
* index on `[:product_id, :user_id], unique: true`
* `belongs_to user`

## `reviews`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`product_id`|bigint|not null, foreign key|
|`author_id`|bigint|not null, foreign key|
|`title`|string|not null|
|`body`|text|not null|
|`rating`|integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id references users`
* `product_id references products`
* index on `author_id`
* index on `product_id`
* `belongs_to user`