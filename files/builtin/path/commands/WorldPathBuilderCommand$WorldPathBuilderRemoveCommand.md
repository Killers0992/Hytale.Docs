# builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderRemoveCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/WorldPathBuilderCommand$WorldPathBuilderRemoveCommand.java`

## Types

### class `WorldPathBuilderRemoveCommand`

```java
class WorldPathBuilderRemoveCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `WorldPathBuilder builder`
- `int index`
- `RequiredArg<Integer> indexArg`  
  _final_

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `getBuilder(ref, store)`
- **ctor** `intValue()`
- **ctor** `remove(index)`
- **ctor** `super("remove", "server.commands.worldpath.builder.remove.desc")`
- **method** `public WorldPathBuilderRemoveCommand()`

