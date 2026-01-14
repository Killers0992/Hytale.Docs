# server/npc/commands/NPCDumpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCDumpCommand.java`

## Types

### class `NPCDumpCommand`

```java
public class NPCDumpCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `IAnnotatedComponentCollection aggregate`
- `IAnnotatedComponentCollection aggregate`
- `JsonArray array`
- `JsonArray array`
- `ComponentInfo componentInfo`
- `ComponentInfo componentInfo`
- `List<String> fields`
- `int i`
- `int i`
- `FlagArg jsonArg`  
  _final_
- `IAnnotatedComponent nestedComponent`
- `IAnnotatedComponent nestedComponent`
- `int nestedComponentCount`
- `< nestedComponentCount`
- `int nestedComponentCount`
- `< nestedComponentCount`
- `JsonObject obj`
- `JsonObject object`
- `ObjectArrayList objectArrayList`
- `Role role`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `add(componentInfo)`
- **ctor** `add(field)`
- **ctor** `append(":\n")`
- **ctor** `append('\n')`
- **ctor** `append(obj)`
- **ctor** `componentCount()`
- **ctor** `componentCount()`
- **method** `void dumpComponent(@Nonnull Role role, @Nonnull IAnnotatedComponent component, int index, int nestingDepth, @Nonnull List<ComponentInfo> infoList)`  
  _static_
- **ctor** `dumpComponent(role, nestedComponent, i, nestingDepth + 1, infoList)`
- **method** `void dumpComponentsAsJson(@Nonnull Role role, @Nonnull IAnnotatedComponent component, int index, int nestingDepth, @Nonnull JsonElement parent)`  
  _static_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(ComponentInfo info : objectArrayList)`
- **ctor** `for(int i = 0; i < nestedComponentCount; i++)`
- **ctor** `for(int i = 0; i < nestedComponentCount; i++)`
- **ctor** `for(String field : fields)`
- **ctor** `getComponent(i)`
- **ctor** `getComponent(i)`
- **ctor** `getFields()`
- **ctor** `getInfo(role, componentInfo)`
- **ctor** `getInfo(role, componentInfo)`
- **ctor** `getRole()`
- **ctor** `if(role != null)`
- **ctor** `if(component instanceof IAnnotatedComponentCollection)`
- **ctor** `if(component instanceof IAnnotatedComponentCollection)`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `public NPCDumpCommand()`
- **method** `new ObjectArrayList()`
- **ctor** `super("dump", "server.commands.npc.dump.desc")`
- **ctor** `withFlagArg("json", "server.commands.npc.dump.json")`

