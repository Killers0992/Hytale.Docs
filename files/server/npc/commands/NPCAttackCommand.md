# server/npc/commands/NPCAttackCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCAttackCommand.java`

## Types

### class `NPCAttackCommand`

```java
public class NPCAttackCommand extends AbstractCommandCollection /* */
```

#### Fields

- `OptionalArg<List<Interaction>> attackArg`  
  _final_
- `CombatSupport combatSupport`
- `List<Interaction> sequences`

#### Methods / Constructors

- **method** `public ClearAttackCommand()`
- **ctor** `clearAttackOverrides()`
- **ctor** `clearAttackOverrides()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(Interaction sequence : sequences)`
- **ctor** `get(context)`
- **ctor** `getCombatSupport()`
- **method** `public NPCAttackCommand()`
- **method** `public SetAttackCommand()`
- **ctor** `super("attack", "server.commands.npc.attack.desc")`
- **ctor** `super("", "server.commands.npc.attack.desc")`
- **ctor** `super("clear", "server.commands.npc.attack.clear.desc")`

### class `SetAttackCommand`

```java
static class SetAttackCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `OptionalArg<List<Interaction>> attackArg`  
  _final_
- `CombatSupport combatSupport`
- `List<Interaction> sequences`

#### Methods / Constructors

- **ctor** `clearAttackOverrides()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(Interaction sequence : sequences)`
- **ctor** `get(context)`
- **ctor** `getCombatSupport()`
- **method** `public SetAttackCommand()`
- **ctor** `super("", "server.commands.npc.attack.desc")`

### class `ClearAttackCommand`

```java
static class ClearAttackCommand extends NPCWorldCommandBase /* */
```

#### Methods / Constructors

- **method** `public ClearAttackCommand()`
- **ctor** `clearAttackOverrides()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `super("clear", "server.commands.npc.attack.clear.desc")`

