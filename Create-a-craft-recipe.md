### Create a recipe example
We want to create a crafting recipe to create bunny puff. ![bunny-puff](http://img1.wikia.nocookie.net/__cb20130519195903/dont-starve-game/images/e/e6/Bunny_Puff.png)

with this Ingredients : 1 rabbit ![rabbit](http://img4.wikia.nocookie.net/__cb20121216141613/dont-starve-game/images/f/fd/Rabbit.png) + 2 Beefalo Wool ![beefalo-wool](http://img2.wikia.nocookie.net/__cb20121215144723/dont-starve-game/images/7/7c/Beefalo_Wool.png).

We will make the recipe available in the refine tab ![refine](http://img2.wikia.nocookie.net/__cb20121217112729/dont-starve-game/images/thumb/2/2f/Icon_Refine.png/48px-Icon_Refine.png) when a simple science machine is near ![science-machine](http://img1.wikia.nocookie.net/__cb20121216142540/dont-starve-game/images/thumb/2/25/Science_Machine.png/32px-Science_Machine.png).

As seen in the recipe class, the parameters to create a recipe are : name (mandatory), ingredients (mandatory), tab (mandatory), level (mandatory), placer, min_spacing, nounlock, numtogive

- **name** : we need the identifier-name the game use for the bunny puff. For this, search with CTRL+F in the recipes.lua file.

```lua
Recipe("rabbithouse", {Ingredient("boards", 4), Ingredient("carrot", 10), Ingredient("manrabbit_tail", 4)}, RECIPETABS.TOWN, TECH.SCIENCE_TWO, "rabbithouse_placer")
```
Here i find the recipe for the rabbit house that need 4 bunny puff, called "manrabbit_tail"
bunny puff identifier-name is "manrabbit_tail"

```lua
name="manrabbit_tail"
```

- **ingredients** : Here I do the same and search the identifier-name the game use for rabbit and beefalo wools.

```lua
Recipe("turf_carpetfloor", {Ingredient("boards", 1), Ingredient("beefalowool", 1)}, RECIPETABS.TOWN, TECH.SCIENCE_TWO)
Recipe("researchlab4", {Ingredient("rabbit", 4), Ingredient("boards", 4), Ingredient("tophat", 1)}, RECIPETABS.MAGIC, TECH.SCIENCE_ONE, "researchlab4_placer")
```
beefalo wool identifier-name is "beefalowool" and rabbit identifier-name is simply rabbit.
List the ingredients between braces {} with the number of ingredients needed.

``` lua
Ingredients={Ingredient("beefalowool", 2), Ingredient("rabbit", 1)}
```
- **tab** : We want the refine tab ![refine](http://img2.wikia.nocookie.net/__cb20121217112729/dont-starve-game/images/thumb/2/2f/Icon_Refine.png/48px-Icon_Refine.png) 
[See Tabs doc page](https://github.com/Nsy/dontstarvemods/wiki/Recipes,-Prefabs,-Craft-and-Tabs#tabs)
```lua
tab=RECIPETAB.REFINE
```

- **level** : We want the first science machine ![science-machine](http://img1.wikia.nocookie.net/__cb20121216142540/dont-starve-game/images/thumb/2/25/Science_Machine.png/32px-Science_Machine.png) [See science level doc page](https://github.com/Nsy/dontstarvemods/wiki/Recipes,-Prefabs,-Craft-and-Tabs#science-required)

```lua
level=TECH.SCIENCE_ONE
```

**Finally the recipe is complete**:
```
Recipe("manrabbit_tail",  {Ingredient("beefalowool", 2),Ingredient("rabbit", 1)}, RECIPETABS.REFINE, TECH.SCIENCE_ONE)
```