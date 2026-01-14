# server/core/event/events/ecs/CraftRecipeEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/CraftRecipeEvent.java`

## Types

### class `CraftRecipeEvent`

```java
abstract class CraftRecipeEvent extends CancellableEcsEvent /* */
```

#### Fields

- `CraftingRecipe craftedRecipe`  
  _final_
- `int quantity`  
  _final_

#### Methods / Constructors

- **method** `public CraftRecipeEvent(@Nonnull CraftingRecipe craftedRecipe, int quantity)`
- **method** `CraftingRecipe getCraftedRecipe()`  
  _public_
- **method** `int getQuantity()`  
  _public_
- **method** `public Post(@Nonnull CraftingRecipe craftedRecipe, int quantity)`
- **method** `public Pre(@Nonnull CraftingRecipe craftedRecipe, int quantity)`
- **ctor** `super(craftedRecipe, quantity)`
- **ctor** `super(craftedRecipe, quantity)`

### class `Pre`

```java
final class Pre extends CraftRecipeEvent /* */
```

#### Methods / Constructors

- **method** `public Pre(@Nonnull CraftingRecipe craftedRecipe, int quantity)`
- **ctor** `super(craftedRecipe, quantity)`

### class `Post`

```java
final class Post extends CraftRecipeEvent /* */
```

#### Methods / Constructors

- **method** `public Post(@Nonnull CraftingRecipe craftedRecipe, int quantity)`
- **ctor** `super(craftedRecipe, quantity)`

