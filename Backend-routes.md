# Backend routes

## HTML

* `GET / StaticPagesController#root`

## API endpoints

### `users`

* `POST /api/users` = sign up
* `GET /api/users/:id` = returns the user's favorites and ratings

### `session`

* `POST /api/session` = log in
* `DELETE /api/session` = log out

### `recipes`

* `GET /api/recipes` = returns all recipes and their ingredients, instructions, and authors
* `POST /api/recipes` = create a recipe
* `PUT /api/recipes/:id` = update a recipe
* `DELETE /api/recipes/:id` = destroy a recipe

### `ingredients`

* `POST /api/ingredients` = create an ingredient
* `DELETE /api/ingredients/:id` = destroy an ingredient

### `instructions`

* `POST /api/instructions` = create an instruction
* `DELETE /api/instructions/:id` = destroy an instruction

### `ratings`

* `POST /api/ratings` = create a rating

### `favorites`

* `POST /api/favorites` = create a favorite
* `DELETE /api/favorites/:id` = destroy a favorite