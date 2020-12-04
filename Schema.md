# Users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

`username`, `email`, and `session_token` are indexed because they require uniqueness

# Stories
| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| `id`        | integer   | not null, primary key                       |
| `title`     | string    | not null                                    |
| `user_id`   | integer   | not null, indexed                           |
| `complete`  | boolean   | not null, inclusion: {in: [:true, :false] } |

`user_id` is indexed

# Chapters
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `title`          | string    | not null              |
| `user_id`        | integer   | not null, indexed     |
| `story_id`       | integer   | not null, indexed     |
| `body`           | text      |                       |
| `chapter_number` | integer   | not null              |
| `published`      | boolean   | not null              |

`user_id` and `story_id` are indexed
* store in database formatting thru library

# Collections
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null              |
| `user_id`   | integer   | not null, indexed     |

No indexes needed

# Story_collections
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `collection_id` | integer   | not null, indexed     |
| `story_id`      | integer   | not null, indexed     |

Uniqueness on [:collection_id, :story_id] to remove duplicate stories in collections

# Comments

| column name         | data type | details               |
|---------------------|-----------|-----------------------|
| `id`                | integer   | not null, primary key |
| `commenter_id`      | integer   | not null, indexed     |
| `chapter_id`        | integer   | not null, indexed     |
| `parent_comment_id` | integer   | indexed               |
| `body`              | string    | not null              |

Indexes on commenter, chapter, and parent commenter
* note: do I have to put indexes on every single paragraph if I want comments to be available on each paragraph?
* comments on paragraphs is BONUS MVP

# Votes

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `voter_id`   | integer   | not null, indexed     |
| `chapter_id` | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

Uniqueness on [:voter_id, :chapter_id] to remove extra votes on a single chapter
