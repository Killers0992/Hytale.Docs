# builtin/blockphysics/BlockPhysicsPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blockphysics/BlockPhysicsPlugin.java`

## Types

### class `BlockPhysicsPlugin`

```java
public class BlockPhysicsPlugin extends JavaPlugin
```

#### Fields

- `List<String> failedToValidatePrefabs`
- `long start`
- `List<ValidationOption> validatePrefabs`

#### Methods / Constructors

- **method** `public BlockPhysicsPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `failed(true, "failed to validate prefabs")`
- **ctor** `nanoTime()`
- **ctor** `register(LoadAssetEvent.class, BlockPhysicsPlugin::validatePrefabs)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `validateAllPrefabs(validatePrefabs)`
- **method** `void validatePrefabs(@Nonnull LoadAssetEvent event)`  
  _static_
- **ctor** `valuesOf(Options.VALIDATE_PREFABS)`

