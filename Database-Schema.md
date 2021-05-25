[](https://github.com/lefuller/printsy/wiki/schema#schema)Schema
=======================================================================================================

[](https://github.com/lefuller/printsy/wiki/schema#users)`users`
-------------------------------------------------------------------

| column name | data type | details |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on `username, unique: true`
-   index on `email, unique: true`
-   index on `session_token, unique: true`

[](https://github.com/lefuller/printsy/wiki/schema#products) `products`
----------------------------------------------------------------------

| column name | data type | details |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `product_name` | string | not null, indexed |
| `description` | string | not null |
| `price` | integer | not null, indexed |
| `category_id` | integer | not null, unique, indexed, foreign key |
| `seller_id` | integer | not null, unique, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `seller_id, unique: true`
-   index on: `category_id, unique: true`
-   index on: `price`
-   index on: `product_name`
