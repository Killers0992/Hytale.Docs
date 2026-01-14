# server/core/event/events/player/PlayerCraftEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/player/PlayerCraftEvent.java`

## Types

### class `PlayerCraftEvent`

```java
public class PlayerCraftEvent extends PlayerEvent<String> /* */
```

#### Fields

- `CraftingRecipe craftedRecipe`  
  _final_
- `int quantity`  
  _final_

#### Methods / Constructors

- **method** `CraftingRecipe getCraftedRecipe()`  
  _public_
- **method** `int getQuantity()`  
  _public_
- **method** `public PlayerCraftEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, CraftingRecipe craftedRecipe, int quantity)`
- **ctor** `super(ref, player)`
- **method** `String toString()`  
  _public_

