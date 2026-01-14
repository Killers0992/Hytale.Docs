# builtin/model/commands/ModelCommand$ModelSetCommand$ModelSetOtherCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/model/commands/ModelCommand$ModelSetCommand$ModelSetOtherCommand.java`

## Types

### class `ModelSetOtherCommand`

```java
class ModelSetOtherCommand extends CommandBase /* */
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

