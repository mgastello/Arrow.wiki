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
* `has_one cart`
* `has_many favorites`

## `carts`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`user_id`|references|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `user_id foreign_key: true`

## `products`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`name`|string|not null|
|`price`|decimal|not null|
|`description`|text|not null|

## `favorites`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`user_id`|references|not null, foreign key|
|`product_id`|references|not null, foreign key|
* index on `user_id foreign_key: true`
* index on `product_id foreign_key: true`

## `reviews`
|**column name**|**data type**|**details**|
|---|---|---|
|`id`|bigint|not null, primary key|
|`product_id`|references|not null, foreign key|
|`author_id`|references|not null, foreign key|
|`title`|string|not null|
|`body`|text|not null|
|`rating`|integer|not null|
* index on `product_id foreign_key: true`
* index on `author_id foreign_key: true`