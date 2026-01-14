# builtin/model/commands/ModelCommand$ModelResetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/model/commands/ModelCommand$ModelResetCommand.java`

## Types

### class `ModelResetCommand`

```java
class ModelResetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `CosmeticsModule cosmeticsModule`
- `CosmeticsModule cosmeticsModule`
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerSkinComponent playerSkinComponent`
- `PlayerSkinComponent playerSkinComponent`
- `Ref<EntityStore> ref`
- `Float scale`
- `Float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `PlayerSkinComponent skinComponent`
- `PlayerSkinComponent skinComponent`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "clear" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(skinComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(skinComponent == null)`
- **ctor** `ModelResetCommand()`
- **ctor** `ModelResetOtherCommand()`
- **ctor** `setNetworkOutdated()`
- **ctor** `setNetworkOutdated()`
- **ctor** `super("reset", "server.commands.model.reset.desc")`
- **ctor** `super("server.commands.model.reset.other.desc")`

### class `ModelResetOtherCommand`

```java
static class ModelResetOtherCommand extends CommandBase /* */
```

#### Fields

- `CosmeticsModule cosmeticsModule`
- `Model newModel`
- `Model newModel`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `PlayerSkinComponent playerSkinComponent`
- `Ref<EntityStore> ref`
- `Float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `PlayerSkinComponent skinComponent`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(skinComponent == null)`
- **ctor** `ModelResetOtherCommand()`
- **ctor** `setNetworkOutdated()`
- **ctor** `super("server.commands.model.reset.other.desc")`

