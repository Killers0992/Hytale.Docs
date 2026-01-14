# builtin/buildertools/commands/PrefabCommand$PrefabLoadCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PrefabCommand$PrefabLoadCommand.java`

## Types

### class `PrefabLoadCommand`

```java
class PrefabLoadCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `List<PrefabStore.AssetPackPrefabPath> assetPaths`
- `BuilderToolsPlugin.BuilderState builderState`
- `Path defaultRoot`
- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getAllAssetPrefabPaths()`
- **ctor** `getState(playerComponent, playerRef)`
- **method** `public PrefabLoadCommand()`
- **ctor** `prefabsPath()`
- **ctor** `requirePermission("hytale.editor.prefab.use")`
- **ctor** `super("load", "server.commands.prefab.load.desc")`

