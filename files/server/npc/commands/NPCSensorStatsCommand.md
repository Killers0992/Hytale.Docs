# server/npc/commands/NPCSensorStatsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCSensorStatsCommand.java`

## Types

### class `NPCSensorStatsCommand`

```java
public class NPCSensorStatsCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `IntArrayList buckets`
- `BuilderInfo builderInfo`
- `BuilderSupport builderSupport`
- `int i`
- `int i`
- `int length`
- `int length`
- `String name`
- `NPCEntity npcComponent`
- `NPCEntity> npcPair`
- `NPCPlugin npcPlugin`
- `StringBuilder out`
- `Vector3d pos`
- `int[] ranges`
- `Role role`
- `Builder<Role> roleBuilder`
- `int roleIndex`
- `String roleName`
- `List<String> roles`
- `RoleStats roleStats`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `append("PLY ")`
- **ctor** `append(roleName)`
- **ctor** `append("ENT ")`
- **ctor** `append(roleName)`
- **ctor** `append(label)`
- **ctor** `append(" ")`
- **ctor** `append(label)`
- **ctor** `append(" ")`
- **ctor** `append("- ")`
- **ctor** `buildRole(roleBuilder, builderInfo, builderSupport, roleIndex)`
- **ctor** `catch(Throwable t)`
- **ctor** `clear()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `for(int i = 0; i < roles.size()`
- **ctor** `for(int i = 0; i < buckets.size()`
- **ctor** `for(int range : ranges)`
- **ctor** `formatBuckets(out, roleStats, "B=", true, 20)`
- **ctor** `formatBuckets(out, roleStats, "B=", false, 20)`
- **method** `void formatBuckets(@Nonnull StringBuilder builder, @Nonnull RoleStats roleStats, @Nonnull String label, boolean isPlayer, int width)`  
  _static_
- **ctor** `formatRanges(out, roleStats, "S=", true, RoleStats.RangeType.SORTED, 25)`
- **ctor** `formatRanges(out, roleStats, "U=", true, RoleStats.RangeType.UNSORTED, 9)`
- **ctor** `formatRanges(out, roleStats, "A=", true, RoleStats.RangeType.AVOIDANCE, 9)`
- **ctor** `formatRanges(out, roleStats, "S=", false, RoleStats.RangeType.SORTED, 25)`
- **ctor** `formatRanges(out, roleStats, "U=", false, RoleStats.RangeType.UNSORTED, 9)`
- **ctor** `formatRanges(out, roleStats, "A=", false, RoleStats.RangeType.AVOIDANCE, 9)`
- **method** `void formatRanges(@Nonnull StringBuilder builder, @Nonnull RoleStats roleStats, @Nonnull String label, boolean isPlayer, @Nonnull RoleStats.RangeType rangeType, int width)`  
  _static_
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getBuckets(isPlayer)`
- **ctor** `getBuilder()`
- **ctor** `getFirst()`
- **ctor** `getIndex(name)`
- **ctor** `getRangesSorted(isPlayer, rangeType)`
- **ctor** `getRoleTemplateNames(true)`
- **ctor** `if(roleIndex < 0)`
- **ctor** `if(ranges != null && ranges.length != 0)`
- **method** `new IllegalStateException("No such valid role: " + name)`
- **method** `boolean isRangesEmpty(@Nonnull RoleStats roleStats, boolean isPlayer)`  
  _static_
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **method** `public NPCSensorStatsCommand()`
- **ctor** `remove()`
- **method** `new RoleStats()`
- **ctor** `second()`
- **ctor** `sort(String::compareToIgnoreCase)`
- **ctor** `spawnEntity(store, roleIndex, pos, null, null, null)`
- **method** `new StringBuilder()`
- **ctor** `super("sensorstats", "server.commands.npc.sensorstats.desc")`

