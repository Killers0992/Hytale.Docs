# builtin/buildertools/commands/PrefabCommand$PrefabLoadByNameCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/PrefabCommand$PrefabLoadByNameCommand.java`

## Types

### class `PrefabLoadByNameCommand`

```java
class PrefabLoadByNameCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RecursivePrefabLoader.BlockSelectionLoader blockSelectionLoader`
- `FlagArg childrenFlag`  
  _final_
- `String finalName`
- `Path finalPrefabStorePath`
- `BlockSelection> loader`
- `String name`
- `RequiredArg<String> nameArg`  
  _final_
- `Player playerComponent`
- `boolean prefabExists`
- `BlockSelection> prefabGetter`
- `Path prefabStorePath`
- `Path resolvedPrefabPath`
- `String storeName`
- `DefaultArg<String> storeNameArg`  
  _final_
- `String storeType`
- `DefaultArg<String> storeTypeArg`  
  _final_

#### Methods / Constructors

- **ctor** `BlockSelectionLoader(finalPrefabStorePath, prefabGetter)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `findAssetPrefabPath(finalName)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAssetPrefabsPath()`
- **ctor** `getParent()`
- **ctor** `getServerPrefabsPath()`
- **ctor** `getWorldGenPrefabsPath(storeName)`
- **ctor** `getWorldGenPrefabsPath(storeName)`
- **ctor** `if(foundPath != null)`
- **ctor** `if(prefabGetter == null)`
- **ctor** `if(prefabExists)`
- **method** `public PrefabLoadByNameCommand()`
- **ctor** `super("server.commands.prefab.load.desc")`
- **ctor** `switch(storeType)`
- **ctor** `withFlagArg("children", "server.commands.prefab.load.children.desc")`

