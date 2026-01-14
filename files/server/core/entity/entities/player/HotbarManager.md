# server/core/entity/entities/player/HotbarManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/HotbarManager.java`

## Types

### class `HotbarManager`

```java
public class HotbarManager
```

#### Fields

- `BuilderCodec<HotbarManager> CODEC`  
  _final_
- `int currentHotbar`  
  _private_
- `boolean currentlyLoadingHotbar`  
  _private_
- `ItemContainer hotbar`
- `int HOTBARS_MAX`  
  _final_
- `Message MESSAGE_GENERAL_HOTBAR_INVALID_GAME_MODE`  
  _final_
- `Message MESSAGE_GENERAL_HOTBAR_INVALID_SLOT`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `ItemContainer savedHotbar`
- `ItemContainer[] savedHotbars`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `forEach(hotbar::setItemStackForSlot)`
- **method** `int getCurrentHotbarIndex()`  
  _public_
- **ctor** `getHotbar()`
- **method** `boolean getIsCurrentlyLoadingHotbar()`  
  _public_
- **ctor** `if(hotbarIndex < 0 || hotbarIndex > 9)`
- **ctor** `if(hotbarIndex < 0 || hotbarIndex > 9)`
- **ctor** `if(this.savedHotbars[hotbarIndex] != null)`
- **method** `void loadHotbar(@Nonnull Ref<EntityStore> playerRef, short hotbarIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `removeAllItemStacks()`
- **ctor** `requireNonNull(hotbar)`
- **method** `void saveHotbar(@Nonnull Ref<EntityStore> playerRef, short hotbarIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `sendMessage(MESSAGE_GENERAL_HOTBAR_INVALID_SLOT)`
- **ctor** `sendMessage(MESSAGE_GENERAL_HOTBAR_INVALID_GAME_MODE)`
- **ctor** `sendMessage(MESSAGE_GENERAL_HOTBAR_INVALID_SLOT)`
- **ctor** `sendMessage(MESSAGE_GENERAL_HOTBAR_INVALID_GAME_MODE)`
- **ctor** `translation("server.general.hotbar.invalidSlot")`
- **ctor** `translation("server.general.hotbar.invalidGameMode")`

