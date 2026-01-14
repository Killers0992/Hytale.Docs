# builtin/instances/command/InstancesCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/command/InstancesCommand.java`

## Types

### class `InstancesCommand`

```java
public class InstancesCommand extends AbstractPlayerCommand
```

#### Fields

- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "instance", "inst" })`
- **ctor** `addAliases(new String[] { "modify" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public InstancesCommand()`
- **method** `public InstancesEditCommand()`
- **ctor** `super("instances", "server.commands.instances.desc")`
- **ctor** `super("edit", "server.commands.instances.edit.desc")`

### class `InstancesEditCommand`

```java
static class InstancesEditCommand extends AbstractCommandCollection
```

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "modify" })`
- **method** `public InstancesEditCommand()`
- **ctor** `super("edit", "server.commands.instances.edit.desc")`

