# builtin/buildertools/commands/StackCommand$StackWithCountCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/StackCommand$StackWithCountCommand.java`

## Types

### class `StackWithCountCommand`

```java
class StackWithCountCommand extends AbstractPlayerCommand /* */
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

