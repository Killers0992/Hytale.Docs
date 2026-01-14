# server/core/modules/prefabspawner/commands/PrefabSpawnerSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/prefabspawner/commands/PrefabSpawnerSetCommand.java`

## Types

### class `PrefabSpawnerSetCommand`

```java
public class PrefabSpawnerSetCommand extends TargetPrefabSpawnerCommand /* */
```

#### Fields

- `return defaultValue`
- `OptionalArg<Double> defaultWeightArg`  
  _final_
- `boolean fitHeightmap`
- `OptionalArg<Boolean> fitHeightmapArg`  
  _final_
- `boolean inheritHeightCheck`
- `OptionalArg<Boolean> inheritHeightCheckArg`  
  _final_
- `boolean inheritSeed`
- `OptionalArg<Boolean> inheritSeedArg`  
  _final_
- `Message MESSAGE_COMMANDS_PREFAB_SPAWNER_SET`  
  _final_
- `String prefabPath`
- `RequiredArg<String> prefabPathArg`  
  _final_
- `PrefabWeights prefabWeights`
- `Boolean value`
- `double weight`

#### Methods / Constructors

- **ctor** `doubleValue()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, @Nonnull PrefabSpawnerState prefabSpawner)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getOrDefault(this.fitHeightmapArg, context, true)`
- **ctor** `getOrDefault(this.inheritSeedArg, context, true)`
- **ctor** `getOrDefault(this.inheritHeightCheckArg, context, true)`
- **method** `boolean getOrDefault(@Nonnull OptionalArg<Boolean> arg, @Nonnull CommandContext context, boolean defaultValue)`  
  _static_
- **ctor** `getPrefabWeights()`
- **ctor** `markNeedsSaving()`
- **method** `public PrefabSpawnerSetCommand()`
- **method** `new PrefabWeights()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_PREFAB_SPAWNER_SET)`
- **ctor** `setDefaultWeight(weight)`
- **ctor** `setFitHeightmap(fitHeightmap)`
- **ctor** `setInheritHeightCondition(inheritHeightCheck)`
- **ctor** `setInheritSeed(inheritSeed)`
- **ctor** `setPrefabPath(prefabPath)`
- **ctor** `setPrefabWeights(prefabWeights)`
- **ctor** `super("set", "server.commands.prefabspawner.set.desc")`
- **ctor** `translation("server.commands.prefabspawner.set")`

