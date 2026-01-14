# server/core/modules/prefabspawner/commands/PrefabSpawnerWeightCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/prefabspawner/commands/PrefabSpawnerWeightCommand.java`

## Types

### class `PrefabSpawnerWeightCommand`

```java
public class PrefabSpawnerWeightCommand extends TargetPrefabSpawnerCommand /* */
```

#### Fields

- `String prefab`
- `RequiredArg<String> prefabArg`  
  _final_
- `PrefabWeights prefabWeights`
- `Float weight`
- `RequiredArg<Float> weightArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull WorldChunk chunk, @Nonnull PrefabSpawnerState prefabSpawner)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPrefabWeights()`
- **ctor** `markNeedsSaving()`
- **method** `public PrefabSpawnerWeightCommand()`
- **method** `new PrefabWeights()`
- **ctor** `removeWeight(prefab)`
- **ctor** `setPrefabWeights(prefabWeights)`
- **ctor** `super("weight", "server.commands.prefabspawner.weight.desc")`

