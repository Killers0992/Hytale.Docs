# server/npc/commands/NPCRoleCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCRoleCommand.java`

## Types

### class `NPCRoleCommand`

```java
public class NPCRoleCommand extends NPCWorldCommandBase /* */
```

#### Fields

- `RequiredArg<BuilderInfo> roleArg`  
  _final_
- `BuilderInfo roleInfo`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `get(context)`
- **method** `public GetRoleCommand()`
- **method** `public NPCRoleCommand()`
- **ctor** `super("role", "server.commands.npc.role.desc")`
- **ctor** `super("server.commands.npc.role.get.desc")`

### class `GetRoleCommand`

```java
static class GetRoleCommand extends NPCWorldCommandBase /* */
```

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `public GetRoleCommand()`
- **ctor** `super("server.commands.npc.role.get.desc")`

