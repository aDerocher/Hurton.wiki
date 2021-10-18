## Users
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| id          | int         | pk, not null |
| firstName   | String(100) | Not Null     |
| lastName    | String(100) | Not Null     |
| email       | String(255) | Not Null     |
| password    | String(24)  | Not Null     |
| dob         | datetime    |              |
| created_at  | datetime    | Not Null     |
| updated_at  | datetime    | Not Null     |
|             |             |              |

## Wishlist (same layout as cart)
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | int       | pk, Not Null            |
| user_id     | int       | fk > users.id, Not Null |
| jacket_id   | int       | fk > jackets.id         |
| hat_id      | int       | fk > hats.id            |
| pants.id    | int       | fk > hats.id            |
| board_id    | int       | fk > boards.id          |
| boot_id     | int       | fk > boots.id           |
| binding_id  | int       | fk > bindings.id        |
| created_at  | datetime  | Not Null                |

## Cart (same layout as wishlist)
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | int       | pk, Not Null            |
| user_id     | int       | fk > users.id, Not Null |
| jacket_id   | int       | fk > jackets.id         |
| hat_id      | int       | fk > hats.id            |
| pants.id    | int       | fk > hats.id            |
| board_id    | int       | fk > boards.id          |
| boot_id     | int       | fk > boots.id           |
| binding_id  | int       | fk > bindings.id        |
| created_at  | datetime  | Not Null                |

## Reviews
| Column Name | Data Type     | Details                 |
|-------------|---------------|-------------------------|
| id          | int           | pk, Not Null            |
| user_id     | int           | fk > users.id, Not Null |
| title       | varchar(100   | Not Null                |
| content     | varchar(1000) | Not Null                |
| rating      | int           | Not Null                |
| jacket_id   | int           | fk > jackets.id         |
| hat_id      | int           | fk > hats.id            |
| pants.id    | int           | fk > hats.id            |
| board_id    | int           | fk > boards.id          |
| boot_id     | int           | fk > boots.id           |
| binding_id  | int           | fk > bindings.id        |
| created_at  | datetime      | Not Null                |

## ReviewLikes
| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | int       | pk, Not Null            |
| user_id     | int       | fk > users.id, Not Null |
| review_id   | int       | fk > reviews.id         |
| like        | boolean   | Not Null                |
|             |           |                         |


***
# Item Tables
***

### Jackets
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| id          | int         | pk, Not Null |
| name        | varchar(50) | Not Null     |
| price       | int         | Not Null     |
| size        | varchar(50) | Not Null     |
| gender      | varchar(50) | Not Null     |
| color       | varchar(50) | Not Null     |
| category    | varchar(50) | Not Null     |
| condition   | varchar(50) | Not Null     |

### Pants
| Column Name | Data Type   | Details      |
|-------------|-------------|--------------|
| id          | int         | pk, Not Null |
| name        | varchar(50) | Not Null     |
| price       | int         | Not Null     |
| size        | varchar(50) | Not Null     |
| gender      | varchar(50) | Not Null     |
| color       | varchar(50) | Not Null     |
| category    | varchar(50) | Not Null     |
| condition   | varchar(50) | Not Null     |