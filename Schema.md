[](https://github.com/lefuller/printsy/wiki/schema#users)`users`
-------------------------------------------------------------------

| column name | data type | details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `username, unique: true`
-   index on: `email, unique: true`
-   index on: `session_token, unique: true`
-   `has_one` `cart` association 
-   `has_many` `reviews` association

[](https://github.com/lefuller/printsy/wiki/schema#products) `products`
----------------------------------------------------------------------

| column name | data type | details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `description` | string | not null |
| `price` | integer | not null, indexed |
| `product_category_id` | integer | not null, unique, indexed, foreign key |
| `seller_id` | integer | not null, unique, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `seller_id, unique: true`
-   index on: `product_category_id, unique: true`
-   index on: `price`
-   index on: `product_name`
-   `has_many` `categories` association though `product_categories`
-   `belongs_to` `cart` association

[](https://github.com/lefuller/printsy/wiki/schema#carts) `carts`
----------------------------------------------------------------------

| column name | data type | details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `user_id`
-   `belongs_to` `user` association
-   `has_many` `cart_items` association

[](https://github.com/lefuller/printsy/wiki/schema#cart_items) `cart_items`
----------------------------------------------------------------------

| column name | data type | details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `quantity` | integer | not null |
| `cart_id` | integer | not null, indexed, foreign key|
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `user_id`
-   index on: `cart_id`
-   index on: `product_id`
-   `belongs_to` `cart` association


[](https://github.com/lefuller/printsy/wiki/schema#reviews) `reviews`
----------------------------------------------------------------------
| column name | data type | details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `rating` | integer | not null, indexed |
| `body` | text | not null |
| `product_id` | integer | not null, unique, indexed, foreign key |
| `reviewer_id` | integer | not null, unique, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `product_id, unique: true`
-   index on: `reviewer_id, unique: true`
-   index on: `rating`
-   `belongs_to` `user` association

[](https://github.com/lefuller/printsy/wiki/schema#categories) `categories`
----------------------------------------------------------------------

| Column | Data Type | Details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `name` | string | not null, index, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `name, unique: true`
-   `belongs_to` `product_categories` association

[](https://github.com/lefuller/printsy/wiki/schema#product_categories) `product_categories`
----------------------------------------------------------------------

| Column | Data Type | Details |
| :-- | :-- | :-- |
| `id` | integer | not null, primary key |
| `product_id` | integer | not null, index, unique |
| `category_id` | integer | not null, index |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on: `product_id, unique: true`
-   index on: `category_id`
-   `belongs_to` `product` association
-   `has_many` `categories` association