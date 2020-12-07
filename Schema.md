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

** `username` is indexed, `unique: true`
** `email` is indexed, `unique: true`
** `session_token` is indexed, `unique: true`

# Stories
| column name | data type | details                                     |
|-------------|-----------|---------------------------------------------|
| `id`        | integer   | not null, primary key                       |
| `title`     | string    | not null                                    |
| `user_id`   | integer   | not null, indexed                           |
| `complete`  | boolean   | not null, inclusion: {in: [:true, :false] } |

** `user_id` is indexed, refers to `users`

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

**`user_id` is indexed, refers to `users`
**`story_id` is indexed, refers to `stories`
** requires text-editing formatting inside body, like bold and italics and new paragraphs

# Collections
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null              |
| `user_id`   | integer   | not null, indexed     |

** `user_id` is indexed, refers to `users`

# Story_collections
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `collection_id` | integer   | not null, indexed     |
| `story_id`      | integer   | not null, indexed     |

** `collection_id` refers to `collections`
** `story_id` refers to `stories`
** Uniqueness on [:collection_id, :story_id] to remove duplicate stories in collections

# Comments

| column name         | data type | details               |
|---------------------|-----------|-----------------------|
| `id`                | integer   | not null, primary key |
| `commenter_id`      | integer   | not null, indexed     |
| `chapter_id`        | integer   | not null, indexed     |
| `parent_comment_id` | integer   | indexed               |
| `body`              | string    | not null              |

** `commenter_id` refers to `users` 
** `chapter_id` refers to `chapters`
** `parent_comment_id` refers to another `comment`
** comments on paragraphs is BONUS FEATURE

# Votes

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `voter_id`   | integer   | not null, indexed     |
| `chapter_id` | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

** `voter_id` refers to `users`
** `chapter_id` refers to `chapters`
** Uniqueness on [:voter_id, :chapter_id] to remove duplicate votes on a single chapter from the same user
