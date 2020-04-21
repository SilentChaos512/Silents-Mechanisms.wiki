No special support is added, but CraftTweaker already supports removing any type of recipe.

# Removing Recipes

In general, removing recipes is done like so:

`<recipetype:recipe_type>.removeByName("recipe_path");`

Replace `recipe_type` with the recipe type of the machine. This can be found on the machine's wiki page. Available types as of time of writing are listed below. Replace `recipe_path` with the recipe ID (you can view all recipes [here](https://github.com/SilentChaos512/Silents-Mechanisms/tree/1.15/src/main/resources/data/silents_mechanisms/recipes)).

## Full Example

`<recipetype:silents_mechanisms:alloy_smelting>.removeByName("silents_mechanisms:alloy_smelting/steel");`

This removes the alloy smelter recipe for steel ingots.

## Recipe Types

Updated 2020-04-21

* `silents_mechanisms:alloy_smelting`
* `silents_mechanisms:compressing`
* `silents_mechanisms:crushing`
* `silents_mechanisms:drying`
* `silents_mechanisms:mixing`
* `silents_mechanisms:refining`
* `silents_mechanisms:solidifying`


