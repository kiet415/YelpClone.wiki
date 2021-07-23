# Database Schema

## Users
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| email           | str       | not null, unique      |
| name            | str       | not null              |
| password_digest | str       | not null              |
| session_token   | str       | not_null, unique      |