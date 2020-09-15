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

* Index on `username, unique:true`
* Index on `email, unique:true`
* index on `session_token, unique: true`

# Artists
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| ID          | integer   | not null, primary key |
| name        | string    | not null              |
| description | text      | not null              |
| user_id     | integer   | indexed               |

`user_id` points to `users`
index on `user_id, optional:true`

# Albums
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `ID`           | integer   | not null, primary key          |
| `title`        | string    | not null                       |
| `desciption`   | text      | not null                       |
| `year`         | integer   | not null                       |
| `artist_id`    | integer   | not null, indexed, foreign key |
| `uploader_id`  | integer   | not null, indexed, foreign key |


# Songs
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| `ID`           | integer   | not null, primary key          |
| `lyrics`       | text      | not null                       |
| `title`        | string    | not null                       |
| `primary tag`  | string    | not null
| `album_id`     | integer   | not null, indexed, foreign key |
| `uploader_id`  | integer   | not null, indexed, foreign key |

* index on `artist_id`
* index on `album_id, optional:true`
* index on `uploader_id`
* `artist_id` points to `artists`
* `uploader_id` points to `users`

# Annotations

|  Column Name  | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `ID`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `song_id`     | integer   | not null, indexed, foreign key |

* index on `author_id`
* index on `song_id`
* `author_id` references `users`
* `song_id` references `songs`

# Comments

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `ID`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `commenter_id`| integer   | not null, indexed, foreign key |
| `song_id`     | integer   | not null, indexed, foreign key |

* index on `commenter_id`
* index on `song_id`
* `song_id` points to `songs`
* `commenter_id` points to `users`

# Upvotes

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `ID`          | integer   | not null, primary key          |
| `upvoted_type`| string    | not null                       |
| `upvoted_id`  | integer   | not null, indexed, foreign key |
| `upvoter_id`  | integer   | not null, indexed, foreign key |

* index on `upvoted_id`
* index on `[:upvoted_id, :upvoted_type, :upvoter_id], unique:true`
