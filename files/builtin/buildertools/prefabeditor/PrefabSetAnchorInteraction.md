# builtin/buildertools/prefabeditor/PrefabSetAnchorInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabSetAnchorInteraction.java`

## Types

### class `PrefabSetAnchorInteraction`

```java
public class PrefabSetAnchorInteraction extends SimpleInstantInteraction
```

#### Fields

- `BuilderCodec<PrefabSetAnchorInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `boolean isWithinPrefab`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_ANCHOR_ERROR_NO_ANCHOR_FOUND`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_ANCHOR_SUCCESS`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND`  
  _final_
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `UUID playerUuid`
- `PrefabEditingMetadata prefabEditingMetadata`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `Ref<EntityStore> ref`
- `BlockPosition targetBlock`
- `Vector3i targetBlockPos`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getPrefabEditSession(playerUuid)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getTargetBlock()`
- **ctor** `getUuid()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(type != InteractionType.Primary && type != InteractionType.Secondary)`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(isWithinPrefab)`
- **ctor** `if(prefabEditingMetadata == null)`
- **ctor** `isLocationWithinPrefabBoundingBox(targetBlockPos)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_ANCHOR_ERROR_NO_ANCHOR_FOUND)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_ANCHOR_SUCCESS)`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `translation("server.commands.editprefab.anchor.error.noAnchorFound")`
- **ctor** `translation("server.commands.editprefab.select.error.noPrefabFound")`
- **ctor** `translation("server.commands.editprefab.anchor.success")`
- **method** `new Vector3i(targetBlock.x, targetBlock.y, targetBlock.z)`

