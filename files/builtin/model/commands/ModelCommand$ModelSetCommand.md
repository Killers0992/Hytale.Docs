# builtin/model/commands/ModelCommand$ModelSetCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/model/commands/ModelCommand$ModelSetCommand.java`

## Types

### class `ModelSetCommand`

```java
class ModelSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `Model model`
- `Model model`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `float scale`
- `float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `createScaledModel(modelAsset, scale)`
- **ctor** `createScaledModel(modelAsset, scale)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `generateRandomScale()`
- **ctor** `generateRandomScale()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `ModelSetCommand()`
- **ctor** `ModelSetOtherCommand()`
- **ctor** `super("set", "server.commands.model.set.desc")`
- **ctor** `super("server.commands.model.set.other.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`

### class `ModelSetOtherCommand`

```java
static class ModelSetOtherCommand extends CommandBase /* */
```

#### Fields

- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **ctor** `createScaledModel(modelAsset, scale)`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `generateRandomScale()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `ModelSetOtherCommand()`
- **ctor** `super("server.commands.model.set.other.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`

