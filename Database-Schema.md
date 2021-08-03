# Database Schema

## `users`
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| email           | str       | not null, unique      |
| name            | str       | not null              |
| password_digest | str       | not null              |
| session_token   | str       | not_null, unique      |
* index on username, unique: true
* index on email, unique: true

## `business`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | int       | not null, primary key |
| name         | str       | not null              |
| location     | str       | not null              |
| rating       | float     | not null              |
| phone_number | str       | not null, unique      |
| website      | str       | not null, unique      |
| open_hours   | str       | not null              |
| amenities    | str       | not null              |

## `reviews`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | int       | not null, primary key |
| body          | str       | not null              |
| rating        | float     | not null              |
| `user_id`     | int       | not null, foreign key |
| `business_id` | int       | not null, foreign key |
| date          | str       | not null              |

* user_id references users
* restaurant_id references business