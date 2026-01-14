# builtin/buildertools/prefabeditor/commands/PrefabEditSelectCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditSelectCommand.java`

## Types

### class `PrefabEditSelectCommand`

```java
public class PrefabEditSelectCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Vector3d centerPoint`
- `double distance`
- `double distanceTo`
- `TransformComponent entityTransformComponent`
- `boolean isWithinPrefab`
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND`  
  _final_
- `Message MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_TARGET_FOUND`  
  _final_
- `FlagArg nearestArg`  
  _final_
- `return null`
- `return null`
- `Player playerComponent`
- `Vector3d playerLocation`
- `PrefabEditingMetadata prefabEditingMetadata`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `Vector3i targetBlock`
- `return targetBlock`
- `Ref<EntityStore> targetEntityRef`
- `Vector3i targetLocation`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `distanceTo(playerLocation)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getTargetBlock(ref, 200.0D, componentAccessor)`
- **ctor** `getTargetEntity(ref, componentAccessor)`
- **method** `Vector3i getTargetLocation(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(distance > distanceTo)`
- **ctor** `if(targetLocation == null)`
- **ctor** `if(isWithinPrefab)`
- **ctor** `if(prefabEditingMetadata == null)`
- **ctor** `if(targetBlock != null)`
- **ctor** `if(entityTransformComponent == null)`
- **ctor** `isLocationWithinPrefabBoundingBox(targetLocation)`
- **method** `public PrefabEditSelectCommand()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_NOT_IN_EDIT_SESSION)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_TARGET_FOUND)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_EDIT_PREFAB_SELECT_ERROR_NO_PREFAB_FOUND)`
- **ctor** `setY(0.0D)`
- **ctor** `super("select", "server.commands.editprefab.select.desc")`
- **ctor** `toVector3i()`
- **ctor** `translation("server.commands.editprefab.select.error.noTargetFound")`
- **ctor** `translation("server.commands.editprefab.select.error.noPrefabFound")`
- **ctor** `translation("server.commands.editprefab.notInEditSession")`
- **ctor** `withFlagArg("nearest", "server.commands.editprefab.select.nearest.desc")`

