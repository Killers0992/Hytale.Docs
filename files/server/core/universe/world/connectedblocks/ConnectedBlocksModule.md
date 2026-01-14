# server/core/universe/world/connectedblocks/ConnectedBlocksModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/ConnectedBlocksModule.java`

## Types

### class `ConnectedBlocksModule`

```java
public class ConnectedBlocksModule extends JavaPlugin
```

#### Fields

- `ConnectedBlocksModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_
- `ConnectedBlockRuleSet ruleSet`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public ConnectedBlocksModule(@Nonnull JavaPluginInit init)`
- **method** `ConnectedBlocksModule get()`  
  _static_
- **ctor** `getConnectedBlockRuleSet()`
- **method** `void onBlockTypesChanged(@Nonnull LoadedAssetsEvent<String, BlockType, BlockTypeAssetMap<String, BlockType>> event)`  
  _static_
- **ctor** `register(LoadedAssetsEvent.class, BlockType.class, ConnectedBlocksModule::onBlockTypesChanged)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

