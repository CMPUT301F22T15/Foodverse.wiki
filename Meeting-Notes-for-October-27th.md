- Some unit testing and intent testing must be done for next week. 
- CRC cards should be checked to ensure that any class mentioned in the responsibilities for a class also appears in the collaborators for that class. 
- A README should be added. 

Answers to the questions from today's meeting

How do I get the # of servings for a meal if the ingredients are chosen from storage? If there is no recipe, then there is no need to set a number of servings.

Should we force the user to make a recipe when choosing a meal from their ingredients? No, a meal can contain just ingredients. 

[US 01.01.01](https://github.com/CMPUT301F22T15/Foodverse/issues/14): What are the possible locations? The location list can be fixed at the basic three locations from assignment 1. Letting the user add new locations would be extra functionality. 

[US 01.01.01](https://github.com/CMPUT301F22T15/Foodverse/issues/14) and [US 02.02.01](https://github.com/CMPUT301F22T15/Foodverse/issues/8): Should we support both imperial and metric systems for units? The user can decide which units they would like to use for their ingredients. 

[US 02.01.01](https://github.com/CMPUT301F22T15/Foodverse/issues/7): What are the recipe categories? Recipe categories should reference the type of food in the dish. 

"I want to scale my recipes to adjust the number of servings for the meal plan.". Can you scale the number of servings if the ingredients are chosen from storage? Scaling meals is just for recipes. 

Can we add owned ingredients to a pre-existing recipe (improvising)? ***Owned ingredients can be added to a meal alongside a recipe.*** 

[US 02.02.01](https://github.com/CMPUT301F22T15/Foodverse/issues/8): Can we add ingredients that we do not own to the custom recipes? Unowned ingredients can be added to a meal alongside a recipe. 

[US 01.01.01](https://github.com/CMPUT301F22T15/Foodverse/issues/14) and [US 02.02.01](https://github.com/CMPUT301F22T15/Foodverse/issues/8): Can units also be informal, like "bags" or "cans"? Yes. We can add functionality to let the user define their own informal units. 

[US 03.02.01](https://github.com/CMPUT301F22T15/Foodverse/issues/20): Can we scale by floating points (i.e. 1.5x a meal)? This functionality is not needed. 