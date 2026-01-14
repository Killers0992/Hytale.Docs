# server/core/command/commands/world/entity/stats/EntityStatsDumpCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsDumpCommand.java`

## Types

### class `EntityStatsDumpCommand`

```java
public class EntityStatsDumpCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `EntityStatMap> component`
- `EntityStatValue entityStat`
- `int i`
- `EntityStatMap statMap`
- `ObjectArrayList<Message> values`

#### Methods / Constructors

- **method** `void dumpEntityStatsData(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entities, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `public EntityStatsDumpCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entities)`
- **ctor** `for(int i = 0; i < statMap.size()`
- **ctor** `get(i)`
- **ctor** `getComponent(entity, component)`
- **ctor** `getEntityStatMapComponentType()`
- **ctor** `super("dump", "server.commands.entity.stats.dump.desc")`

