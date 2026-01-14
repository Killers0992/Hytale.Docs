# builtin/crafting/interaction/LearnRecipeInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/crafting/interaction/LearnRecipeInteraction.java`

## Types

### class `LearnRecipeInteraction`

```java
public class LearnRecipeInteraction extends SimpleInstantInteraction
```

#### Fields

- `BuilderCodec<LearnRecipeInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ItemContainer inventory`
- `Item item`
- `KeyedCodec<String> ITEM_ID`  
  _final_
- `String itemId`  
  _protected_
- `String itemId`
- `ItemStack itemInHand`
- `Message itemNameMessage`
- `Message MESSAGE_MODULES_LEARN_RECIPE_INVALID_ITEM`  
  _final_
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getAsset(itemId)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getFromMetadataOrNull(ITEM_ID)`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItemContainer()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(playerRefComponent == null)`
- **ctor** `if(itemId == null)`
- **ctor** `if(this.itemId == null)`
- **ctor** `log("LearnRecipeInteraction requires a Player but was used for: %s", ref)`
- **ctor** `raw("?")`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `translation("server.modules.learnrecipe.invalidItem")`

