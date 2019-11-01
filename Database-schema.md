# Database schema

## `users`

| column name       | data type | details |
| -----------       | --------- | ------- |
| `id`              | integer   | not null, primary key |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `recipes`

| column name             | data type | details |
| -----------             | --------- | ------- |
| `id`                    | integer   | not null, primary key |
| `author_id`             | integer   | not null, indexed, foreign key |
| `title`                 | string    | not null, indexed, unique |
| `servings`              | integer   | not null |
| `average_taste_rating`  | decimal   | indexed |
| `average_effort_rating` | decimal   | indexed |

* `author_id` references `users`
* index on `author_id`
* index on `title, unique: true`
* index on `average_taste_rating`
* index on `average_effort_rating`

## `ingredients`

| column name   | data type | details |
| -----------   | --------- | ------- |
| `id`          | integer   | not null, primary key |
| `recipe_id`   | integer   | not null, indexed, foreign key |
| `item_number` | integer   | not null |
| `ingredient`  | string    | not null |

* `recipe_id` references `recipes`
* index on `recipe_id`

## `instructions`

| column name   | data type | details |
| -----------   | --------- | ------- |
| `id`          | integer   | not null, primary key |
| `recipe_id`   | integer   | not null, indexed, foreign key |
| `step_number` | integer   | not null |
| `instruction` | text      | not null |

* `recipe_id` references `recipes`
* index on `recipe_id`

## `ratings`

| column name     | data type | details |
| -----------     | --------- | ------- |
| `id`            | integer   | not null, primary key |
| `recipe_id`     | integer   | not null, indexed, foreign key |
| `author_id`     | integer   | not null, indexed, foreign key |
| `taste_rating`  | integer   | not null |
| `effort_rating` | integer   | not null |

* `recipe_id` references `recipes`
* `author_id` references `users`
* index on `recipe_id`
* index on `[recipe_id, author_id], unique: true`

## `favorites`

| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `recipe_id` | integer   | not null, indexed, foreign key |
| `user_id`   | integer   | not null, indexed, foreign key |

* `recipe_id` references `recipes`
* `user_id` references `users`
* index on `user_id`
* index on `[recipe_id, user_id], unique: true`