```JavaScript
{
  entities: {  
    users: {
      1: {
        id: 1,
        username: "renata",
        authored_recipe_ids: [1, 2],
        favorite_recipe_ids: [3, 4]
      }
    },
    recipes: {
      1: {
        id: 1,
        author_id: 1,
        title: "rice krispy treats",
        servings: 16,
        average_taste_rating: 4.5,
        average_effort_rating: 2.2,
      }
    },
    ingredients: {
      1: {
        id: 1,
        recipe_id: 1,
        item_number: 1,
        ingredient: "1/2 cup butter"
      }
    },
    instructions: {
      1: {
        id: 1,
        recipe_id: 1,
        step_number: 1,
        instruction: "Melt butter in a large pot over low heat"
      }
    },
    ratings: {
      1: {
        id: 1,
        recipe_id: 1,
        author_id: 2,
        taste_rating: 4,
        effort_rating: 2
      }
    },
    favorites: {
      1: {
        id: 1,
        recipe_id: 1,
        userid: 2
      }
    }
  },
  ui: {
    sortBy: "EFFORT_ASC",
  },
  errors: {
    sessionErrors: ["Username can't be blank", "Password can't be blank"],
    recipeErrors: ["Title can't be blank", "Servings can't be blank"],
    ratingErrors: ["Taste rating can't be blank" "Effort rating can't be blank"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "renata"
    }
  }
}
```