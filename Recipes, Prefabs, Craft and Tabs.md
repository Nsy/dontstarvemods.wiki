### Recipe Class
/steam/SteamApps/common/dont_starve/data/script/recipe.lua

**parameters to create a recipe** : name, ingredients, tab, level, placer, min_spacing, nounlock, numtogive
```lua
[...]
Recipe = Class(function(self, name, ingredients, tab, level, placer, min_spacing, nounlock, numtogive)

    self.name          = name
    self.placer        = placer
    self.ingredients   = ingredients
    self.product       = name
    self.tab           = tab

    self.atlas         = resolvefilepath("images/inventoryimages.xml")

    self.image         = name .. ".tex"
    self.sortkey       = num
    self.level         = level or {}
    self.level.ANCIENT = self.level.ANCIENT or 0
    self.level.MAGIC   = self.level.MAGIC or 0
    self.level.SCIENCE = self.level.SCIENCE or 0
    self.placer        = placer
    self.min_spacing   = min_spacing or 3.2

    self.nounlock      = nounlock or false

    self.numtogive     = numtogive or 1

    num                = num + 1
    Recipes[name]      = self
end)
[...]
```


### Recipe List
/steam/SteamApps/common/dont_starve/data/script/recipes.lua
/steam/SteamApps/common/dont_starve/data/DLC0001/script/recipes.lua (for DLC)
```lua
[...]
--LIGHT
Recipe("campfire", {Ingredient("cutgrass", 3),Ingredient("log", 2)}, RECIPETABS.LIGHT, TECH.NONE, "campfire_placer")
Recipe("firepit", {Ingredient("log", 2),Ingredient("rocks", 12)}, RECIPETABS.LIGHT, TECH.NONE, "firepit_placer")
Recipe("torch", {Ingredient("cutgrass", 2),Ingredient("twigs", 2)}, RECIPETABS.LIGHT, TECH.NONE)
[...]
--STRUCTURES
Recipe("treasurechest", {Ingredient("boards", 3)}, RECIPETABS.TOWN, TECH.SCIENCE_ONE, "treasurechest_placer",1)
Recipe("homesign", {Ingredient("boards", 1)}, RECIPETABS.TOWN, TECH.SCIENCE_ONE, "homesign_placer")
Recipe("wall_hay_item", {Ingredient("cutgrass", 4), Ingredient("twigs", 2) }, RECIPETABS.TOWN, TECH.SCIENCE_ONE,nil,nil,nil,4)
[...]
```

### Tabs
![tools](http://img3.wikia.nocookie.net/__cb20121217112647/dont-starve-game/images/thumb/4/4d/Icon_Tools.png/48px-Icon_Tools.png) RECIPETABS.TOOLS

![light](http://img4.wikia.nocookie.net/__cb20121217112657/dont-starve-game/images/thumb/0/0a/Icon_Fire.png/48px-Icon_Fire.png) RECIPETABS.LIGHT

![survival](http://img3.wikia.nocookie.net/__cb20121217112703/dont-starve-game/images/thumb/0/08/Icon_Survival.png/48px-Icon_Survival.png) RECIPETAB.SURVIVAL

![food](http://img3.wikia.nocookie.net/__cb20121217112709/dont-starve-game/images/thumb/7/72/Icon_Food.png/48px-Icon_Food.png) RECIPETAB.FARM

![science](http://img3.wikia.nocookie.net/__cb20121217112905/dont-starve-game/images/thumb/e/e7/Icon_Science.png/48px-Icon_Science.png) RECIPETAB.SCIENCE

![fight](http://img3.wikia.nocookie.net/__cb20121217112720/dont-starve-game/images/thumb/b/bb/Icon_Fight.png/48px-Icon_Fight.png) RECIPETAB.WAR

![structure](http://img4.wikia.nocookie.net/__cb20121217112724/dont-starve-game/images/thumb/b/b0/Icon_Build.png/48px-Icon_Build.png) RECIPETAB.TOWN

![refine](http://img2.wikia.nocookie.net/__cb20121217112729/dont-starve-game/images/thumb/2/2f/Icon_Refine.png/48px-Icon_Refine.png) RECIPETAB.REFINE

![magic](http://img4.wikia.nocookie.net/__cb20121220130255/dont-starve-game/images/thumb/4/4d/Icon_Magic.png/48px-Icon_Magic.png) RECIPETAB.MAGIC

![dress](http://img3.wikia.nocookie.net/__cb20121217112738/dont-starve-game/images/thumb/f/fc/Icon_Dress.png/48px-Icon_Dress.png) RECIPETAB.DRESS

![book](http://img3.wikia.nocookie.net/__cb20130626193952/dont-starve-game/images/thumb/f/f3/Book.png/48px-Book.png) (Only available with the fifth Character, Wickerbottom , unlocked after 1280 exp)

### Science required
TECH.NONE = Nothing required

TECH.SCIENCE_ONE = Science Machine required ![science-machine](http://img1.wikia.nocookie.net/__cb20121216142540/dont-starve-game/images/thumb/2/25/Science_Machine.png/32px-Science_Machine.png)

TECH.SCIENCE_TWO = Alchemy Engine required ![alchemy-machine](http://img3.wikia.nocookie.net/__cb20140414111513/dont-starve-game/images/thumb/7/7e/Alchemy_Engine.png/32px-Alchemy_Engine.png)

TECH.MAGIC_ONE = Prestihatitator required ![prestihatitator](http://img3.wikia.nocookie.net/__cb20130717064848/dont-starve-game/images/thumb/0/09/Prestihatitator.png/32px-Prestihatitator.png)

TECH.MAGIC_TWO = Shadow Manipulator required ![Shadow-Manipulator](http://img1.wikia.nocookie.net/__cb20130410072030/dont-starve-game/images/thumb/d/de/Shadow_Manipulator.png/32px-Shadow_Manipulator.png)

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

```lua
tab=RECIPETAB.REFINE
```

- **level** : We want the first science machine ![science-machine](http://img1.wikia.nocookie.net/__cb20121216142540/dont-starve-game/images/thumb/2/25/Science_Machine.png/32px-Science_Machine.png)

```lua
level=TECH.SCIENCE_ONE
```

**Finally the recipe is complete**:
```
Recipe("manrabbit_tail",  {Ingredient("beefalowool", 2),Ingredient("rabbit", 1)}, RECIPETABS.REFINE, TECH.SCIENCE_ONE)
```