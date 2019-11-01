# Backend routes

## HTML

* `GET / StaticPagesController#root`

## API endpoints

### `users`

* `POST /api/users` = sign up

### `session`

* `POST /api/session` = log in
* `DELETE /api/session` = log out

### `recipes`

* `GET /api/recipes` = returns recipes (sometimes filtered by author)
* `POST /api/recipes` = create a recipe
* `GET /api/recipes/:id` = show a recipe and its author, ingredients, instructions, ratings, and favorites
* `PUT /api/recipes/:id` = update a recipe
* `DELETE /api/recipe/:id` = destroy a recipe

### `ingredients`

* `POST /api/ingredients` = create an ingredient
* `DELETE /api/ingredients/:id` = destroy an ingredient

### `instructions`

* `POST /api/instructions` = create an instruction
* `DELETE /api/instructions/:id` = destroy an instruction

### `ratings`

* `POST /api/ratings` = create a rating

### `favorites`

* `GET /api/users/:id/favorites` = returns favorites
* `POST /api/favorites` = create a favorite
* `DELETE /api/favorites/:id` = destroy a favorite