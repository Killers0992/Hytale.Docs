# server/core/command/commands/world/entity/stats/EntityStatsAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/world/entity/stats/EntityStatsAddCommand.java`

## Types

### class `EntityStatsAddCommand`

```java
public class EntityStatsAddCommand extends AbstractTargetEntityCommand /* */
```

#### Fields

- `int entityStatIndex`
- `EntityStatMap entityStatMapComponent`
- `String entityStatName`
- `RequiredArg<String> entityStatNameArg`  
  _final_
- `float newValueOfStat`
- `int statAmount`
- `RequiredArg<Integer> statAmountArg`  
  _final_

#### Methods / Constructors

- **method** `void addEntityStat(@Nonnull CommandContext context, @Nonnull List<Ref<EntityStore>> entityRefs, int statAmount, @Nonnull String entityStatName, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `addStatValue(entityStatIndex, statAmount)`
- **method** `public EntityStatsAddCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull ObjectList<Ref<EntityStore>> entities, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `for(Ref<EntityStore> entity : entityRefs)`
- **ctor** `get(context)`
- **ctor** `getIndex(entityStatName)`
- **ctor** `if(entityStatIndex == Integer.MIN_VALUE)`
- **ctor** `if(entityStatMapComponent == null)`
- **ctor** `intValue()`
- **ctor** `super("add", "server.commands.entity.stats.add.desc")`

