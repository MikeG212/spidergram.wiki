## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email  `      | string    | not null, indexed, unique
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
`email  `      | string    | not null, indexed, unique
`session_token`   | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`bio` | text    |

* index on `email`
* index on `session_token`
---

## `posts`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`caption`      | string   | not null
`user_id`      | bigint    | not null
`created_at`      | datetime    | not null
`updated_at`      | datetime    | not null

* `user_id` references `users`
* index on `user_id`
---

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id`      | bigint    | not null
`post_id`      | bigint    | not null
`created_at`      | datetime    | not null
`updated_at`      | datetime    | not null

* `user_id` references `users`
* index on `user_id`
* `post_id` references `post`
* index on `post_id`

---

## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`body`      | text    | not null
`user_id`      | bigint    | not null
`post_id`      | bigint    | not null
`created_at`      | datetime    | not null
`updated_at`      | datetime    | not null

* `user_id` references `users`
* index on `user_id`
* `post_id` references `post`
* index on `post_id`

---