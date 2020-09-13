# Users

|  # Column Name   |  # Data Type |         # Details             |
|------------------|--------------|-------------------------------|
| `ID`             |    integer   |   not null, primary key       |
| `username`       |    string    |   not null, indexed, unique   |
| `email`          |    string    |   not null, indexed, unique   |
| `password_digest`|    string    |   not null                    |
| `session_token`  |    string    |   not null, indexed, unique   |
| `created_at`     |    datetime  |   not null                    |
| `updated_at`     |    datetime  |   not null                    |

# Annotations

|  Column Name  | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `ID`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `song_id`     | integer   | not null, primary key          |

# Comments

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `ID`          | integer   | not null, primary key |
| `body`        | text      | not null              |
| `commenter_id`| integer   | not null              |
| `song_id`     | integer   | not null              |

# Upvotes

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `ID`          | integer   | not null, primary key |
| `upvoted_type`| string    | not null              |
| `upvoted_id`  | integer   | not null, foreign key |
