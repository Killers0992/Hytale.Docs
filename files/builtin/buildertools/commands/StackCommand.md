# builtin/buildertools/commands/StackCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/StackCommand.java`

## Types

### class `StackCommand`

```java
public class StackCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_
- `RequiredArg<Integer> countArg`  
  _final_
- `RequiredArg<RelativeDirection> directionArg`  
  _final_
- `Vector3i directionVector`
- `FlagArg emptyFlag`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `HeadRotation headRotationComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `OptionalArg<Integer> spacingArg`  
  _final_
- `OptionalArg<Integer> spacingArg`  
  _final_
- `OptionalArg<Integer> spacingArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `void executeStack(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nullable RelativeDirection direction, int count, boolean empty, int spacing)`  
  _static_
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public StackCommand()`
- **method** `public StackWithCountCommand()`
- **method** `public StackWithDirectionAndCountCommand()`
- **ctor** `super("stack", "server.commands.stack.desc")`
- **ctor** `super("server.commands.stack.desc")`
- **ctor** `super("server.commands.stack.desc")`
- **ctor** `toDirectionVector(direction, headRotationComponent)`
- **ctor** `withFlagArg("empty", "server.commands.stack.empty.desc")`
- **ctor** `withFlagArg("empty", "server.commands.stack.empty.desc")`
- **ctor** `withFlagArg("empty", "server.commands.stack.empty.desc")`

### class `StackWithCountCommand`

```java
static class StackWithCountCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `OptionalArg<Integer> spacingArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public StackWithCountCommand()`
- **ctor** `super("server.commands.stack.desc")`
- **ctor** `withFlagArg("empty", "server.commands.stack.empty.desc")`

### class `StackWithDirectionAndCountCommand`

```java
static class StackWithDirectionAndCountCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `RequiredArg<Integer> countArg`  
  _final_
- `RequiredArg<RelativeDirection> directionArg`  
  _final_
- `FlagArg emptyFlag`  
  _final_
- `OptionalArg<Integer> spacingArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **method** `public StackWithDirectionAndCountCommand()`
- **ctor** `super("server.commands.stack.desc")`
- **ctor** `withFlagArg("empty", "server.commands.stack.empty.desc")`

