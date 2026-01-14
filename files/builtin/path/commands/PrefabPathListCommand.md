# builtin/path/commands/PrefabPathListCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/path/commands/PrefabPathListCommand.java`

## Types

### class `PrefabPathListCommand`

```java
public class PrefabPathListCommand extends AbstractWorldCommand /* */
```

#### Fields

- `Message msg`
- `List<IPrefabPath> paths`
- `StringBuilder sb`
- `WorldPathData worldPathDataResource`

#### Methods / Constructors

- **ctor** `append(" ]\n")`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(IPrefabPath path : paths)`
- **ctor** `getAllPrefabPaths()`
- **method** `public PrefabPathListCommand()`
- **ctor** `sendMessage(msg)`
- **method** `new StringBuilder("Active prefab paths:\n")`
- **ctor** `super("list", "server.commands.npcpath.list.desc")`
- **ctor** `translation("server.npc.npcpath.list.prefabPaths")`

