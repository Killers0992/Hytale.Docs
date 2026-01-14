# server/spawning/commands/SpawnSuppressionCommand$Add.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/commands/SpawnSuppressionCommand$Add.java`

## Types

### class `Add`

```java
class Add extends AbstractPlayerCommand /* */
```

#### Fields

- `Holder<EntityStore> holder`
- `Model model`
- `Nameplate nameplate`
- `Vector3f rotation`
- `SpawnSuppression spawnSuppression`
- `RequiredArg<SpawnSuppression> suppressionArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `public Add()`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getRotation()`
- **ctor** `getSpawnMarkerModel()`
- **ctor** `newHolder()`
- **ctor** `super("add", "server.commands.spawning.suppression.add.desc")`

