# builtin/buildertools/prefabeditor/PrefabSelectionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabSelectionInteraction.java`

## Types

### class `PrefabSelectionInteraction`

```java
public class PrefabSelectionInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `Vector3d centerPoint`
- `BuilderCodec<PrefabSelectionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `double distance`
- `double distanceTo`
- `float ENTITY_TARGET_RADIUS`  
  _final_
- `TransformComponent entityTransformComponent`
- `boolean isWithinPrefab`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_TARGET_FOUND`  
  _final_
- `return null`
- `return null`
- `Player playerComponent`
- `Vector3d playerLocation`
- `Vector3d playerPosition`
- `PrefabEditingMetadata prefabEditingMetadata`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `Ref<EntityStore> ref`
- `Vector3i targetBlock`
- `return targetBlock`
- `Ref<EntityStore> targetEntityRef`
- `Vector3i targetLocation`
- `TransformComponent transformComponent`
- `UUID uuid`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `distanceTo(playerLocation)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getPosition()`
- **ctor** `getPrefabEditSession(uuid)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getTargetBlock(ref, 200.0D, componentAccessor)`
- **ctor** `getTargetEntity(ref, 50.0F, componentAccessor)`
- **method** `Vector3i getTargetLocation(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getUuid()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(type != InteractionType.Primary && type != InteractionType.Secondary)`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(type == InteractionType.Secondary)`
- **ctor** `if(distance > distanceTo)`
- **ctor** `if(targetLocation == null)`
- **ctor** `if(isWithinPrefab)`
- **ctor** `if(prefabEditingMetadata == null)`
- **ctor** `if(targetBlock != null)`
- **ctor** `if(entityTransformComponent == null)`
- **ctor** `isLocationWithinPrefabBoundingBox(targetLocation)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_TARGET_FOUND)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND)`
- **ctor** `setY(0.0D)`
- **ctor** `toVector3i()`
- **ctor** `translation("server.commands.editprefab.select.error.noTargetFound")`
- **ctor** `translation("server.commands.editprefab.select.error.noPrefabFound")`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`

