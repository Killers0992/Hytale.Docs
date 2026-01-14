# builtin/buildertools/commands/GlobalMaskCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/GlobalMaskCommand.java`

## Types

### class `GlobalMaskCommand`

```java
public class GlobalMaskCommand extends AbstractPlayerCommand
```

#### Fields

- `BlockMask currentMask`
- `BlockMask mask`
- `RequiredArg<BlockMask> maskArg`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "disable", "c" })`
- **ctor** `catch(IllegalArgumentException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getGlobalMask()`
- **method** `public GlobalMaskClearCommand()`
- **method** `public GlobalMaskCommand()`
- **method** `public GlobalMaskSetCommand()`
- **ctor** `if(currentMask == null)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("gmask", "server.commands.globalmask.desc")`
- **ctor** `super("server.commands.globalmask.desc")`
- **ctor** `super("clear", "server.commands.globalmask.clear.desc")`
- **ctor** `withRequiredArg("mask", "server.commands.globalmask.mask.desc", ArgTypes.BLOCK_MASK)`

### class `GlobalMaskSetCommand`

```java
static class GlobalMaskSetCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BlockMask mask`
- `RequiredArg<BlockMask> maskArg`  
  _final_
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `catch(IllegalArgumentException e)`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **method** `public GlobalMaskSetCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("server.commands.globalmask.desc")`
- **ctor** `withRequiredArg("mask", "server.commands.globalmask.mask.desc", ArgTypes.BLOCK_MASK)`

### class `GlobalMaskClearCommand`

```java
static class GlobalMaskClearCommand extends AbstractPlayerCommand
```

#### Fields

- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "disable", "c" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public GlobalMaskClearCommand()`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("clear", "server.commands.globalmask.clear.desc")`

