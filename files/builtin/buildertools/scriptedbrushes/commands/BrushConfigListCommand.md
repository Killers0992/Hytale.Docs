# builtin/buildertools/scriptedbrushes/commands/BrushConfigListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/commands/BrushConfigListCommand.java`

## Types

### class `BrushConfigListCommand`

```java
public class BrushConfigListCommand extends AbstractPlayerCommand
```

#### Fields

- `BrushConfigCommandExecutor brushConfigCommandExecutor`
- `Message header`
- `int i`
- `ObjectArrayList<Message> objectArrayList1`
- `ObjectArrayList<Message> objectArrayList2`
- `SequenceBrushOperation operation`
- `UUIDComponent uuidComponent`

#### Methods / Constructors

- **method** `public BrushConfigListCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(i)`
- **ctor** `getBrushConfigCommandExecutor()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `size()`
- **ctor** `super("list", "List the brush config operations that are currently set")`
- **ctor** `translation("server.commands.brushConfig.list.globalOperation.header")`
- **ctor** `translation("server.commands.brushConfig.list.sequentialOperation.header")`

