# builtin/model/commands/ModelCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/model/commands/ModelCommand.java`

## Types

### class `ModelCommand`

```java
public class ModelCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `FlagArg bypassScaleLimitsFlag`  
  _final_
- `CosmeticsModule cosmeticsModule`
- `CosmeticsModule cosmeticsModule`
- `CosmeticsModule cosmeticsModule`
- `Model model`
- `Model model`
- `Model model`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `RequiredArg<ModelAsset> modelAssetArg`  
  _final_
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `Model newModel`
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerSkinComponent playerSkinComponent`
- `PlayerSkinComponent playerSkinComponent`
- `PlayerSkinComponent playerSkinComponent`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `float scale`
- `float scale`
- `float scale`
- `Float scale`
- `Float scale`
- `Float scale`
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `OptionalArg<Float> scaleArg`  
  _final_
- `PlayerSkinComponent skinComponent`
- `PlayerSkinComponent skinComponent`
- `PlayerSkinComponent skinComponent`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `PlayerRef targetPlayerRef`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "clear" })`
- **ctor** `createScaledModel(modelAsset, scale)`
- **ctor** `createScaledModel(modelAsset, scale)`
- **ctor** `createScaledModel(modelAsset, scale)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `generateRandomScale()`
- **ctor** `generateRandomScale()`
- **ctor** `generateRandomScale()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get()`
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(skinComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(skinComponent == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(skinComponent == null)`
- **method** `public ModelCommand()`
- **ctor** `ModelOtherCommand()`
- **ctor** `ModelResetCommand()`
- **ctor** `ModelResetOtherCommand()`
- **ctor** `ModelResetOtherCommand()`
- **ctor** `ModelSetCommand()`
- **ctor** `ModelSetOtherCommand()`
- **ctor** `ModelSetOtherCommand()`
- **ctor** `setNetworkOutdated()`
- **ctor** `setNetworkOutdated()`
- **ctor** `setNetworkOutdated()`
- **ctor** `super("model", "server.commands.model.desc")`
- **ctor** `super("server.commands.model.other.desc")`
- **ctor** `super("set", "server.commands.model.set.desc")`
- **ctor** `super("server.commands.model.set.other.desc")`
- **ctor** `super("server.commands.model.set.other.desc")`
- **ctor** `super("reset", "server.commands.model.reset.desc")`
- **ctor** `super("server.commands.model.reset.other.desc")`
- **ctor** `super("server.commands.model.reset.other.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`
- **ctor** `withFlagArg("bypassScaleLimits", "server.commands.model.set.bypassScaleLimits.desc")`

### class `ModelOtherCommand`

```java
static class ModelOtherCommand extends CommandBase /* */
```

#### Fields

- `RequiredArg<PlayerRef> playerArg`  
  _final_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PlayerRef targetPlayerRef`
- `World world`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(playerComponent == null)`
- **ctor** `ModelOtherCommand()`
- **ctor** `super("server.commands.model.other.desc")`

### class `ModelSetCommand`

```java
static class ModelSetCommand extends AbstractPlayerCommand /* */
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

### class `ModelSetOtherCommand`

```java
static class ModelSetOtherCommand extends CommandBase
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

### class `ModelResetCommand`

```java
static class ModelResetCommand extends AbstractPlayerCommand /* */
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

### class `ModelResetOtherCommand`

```java
static class ModelResetOtherCommand extends CommandBase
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

