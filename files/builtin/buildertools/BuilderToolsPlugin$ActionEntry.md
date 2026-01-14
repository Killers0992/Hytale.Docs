# builtin/buildertools/BuilderToolsPlugin$ActionEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/BuilderToolsPlugin$ActionEntry.java`

## Types

### class `ActionEntry`

```java
public class ActionEntry
```

#### Fields

- `BuilderToolsPlugin.Action action`  
  _final_
- `List<SelectionSnapshot<?>> collector`
- `SelectionSnapshot<?> nextSnapshot`
- `List<SelectionSnapshot<?>> snapshots`  
  _final_

#### Methods / Constructors

- **method** `public ActionEntry(BuilderToolsPlugin.Action action, SelectionSnapshot<?> snapshots)`
- **method** `public ActionEntry(BuilderToolsPlugin.Action action, List<SelectionSnapshot<?>> snapshots)`
- **method** `new ActionEntry(this.action, collector)`
- **ctor** `add(nextSnapshot)`
- **ctor** `emptyList()`
- **ctor** `for(SelectionSnapshot<?> snapshot : this.snapshots)`
- **method** `BuilderToolsPlugin.Action getAction()`  
  _public_
- **ctor** `if(nextSnapshot != null)`
- **method** `ActionEntry restore(Ref<EntityStore> ref, Player player, World world, ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `restore(ref, player, world, componentAccessor)`

