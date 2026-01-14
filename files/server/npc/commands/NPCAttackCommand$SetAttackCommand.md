# server/npc/commands/NPCAttackCommand$SetAttackCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCAttackCommand$SetAttackCommand.java`

## Types

### class `SetAttackCommand`

```java
public class SetAttackCommand extends NPCWorldCommandBase /* */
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
- **ctor** `get(context)`
- **ctor** `getCombatSupport()`
- **method** `public SetAttackCommand()`
- **ctor** `super("", "server.commands.npc.attack.desc")`

