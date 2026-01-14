# builtin/buildertools/prefabeditor/commands/PrefabEditUpdateBoxCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/commands/PrefabEditUpdateBoxCommand.java`

## Types

### class `PrefabEditUpdateBoxCommand`

```java
public class PrefabEditUpdateBoxCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg confirmAnchorDeletionArg`  
  _final_
- `BlockSelection currSelection`
- `boolean didMoveAnchor`
- `boolean finalDidMoveAnchor`
- `Player playerComponent`
- `UUID playerUUID`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `PrefabEditingMetadata selectedPrefab`
- `BlockSelection selection`
- `Vector3i selectionMax`
- `Vector3i selectionMax`
- `Vector3i selectionMin`
- `Vector3i selectionMin`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getPrefabEditSession(playerUUID)`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getSelectedPrefab(playerUUID)`
- **ctor** `getSelection()`
- **ctor** `getSelection()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMax()`
- **ctor** `getSelectionMin()`
- **ctor** `getSelectionMin()`
- **ctor** `getUuid()`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(selectedPrefab == null)`
- **ctor** `if(selection == null)`
- **ctor** `if(finalDidMoveAnchor)`
- **method** `boolean isLocationWithinSelection(@Nonnull Vector3i location, @Nonnull BlockSelection selection)`  
  _public_
- **method** `public PrefabEditUpdateBoxCommand()`
- **ctor** `return(location.x >= selectionMin.x && location.x <= selectionMax.x && location.y >= selectionMin.y && location.y <= selectionMax.y && location.z >= selectionMin.z && location.z <= selectionMax.z)`
- **ctor** `super("setBox", "server.commands.editprefab.setbox.desc")`
- **ctor** `withFlagArg("confirm", "server.commands.editprefab.setbox.confirm.desc")`

