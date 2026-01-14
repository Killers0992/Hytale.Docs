# builtin/creativehub/command/HubCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/creativehub/command/HubCommand.java`

## Types

### class `HubCommand`

```java
public class HubCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `World currentHub`
- `CreativeHubWorldConfig hubConfig`
- `CreativeHubWorldConfig hubConfig`
- `CreativeHubEntityConfig hubEntityConfig`
- `World hubInstance`
- `Message MESSAGE_ALREADY_IN_HUB`  
  _final_
- `Message MESSAGE_NOT_IN_HUB_WORLD`  
  _final_
- `return null`
- `World parentWorld`
- `World parentWorld`
- `return parentWorld`
- `Transform returnPoint`
- `ISpawnProvider spawnProvider`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "converge", "convergence" })`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `findParentHubWorld(store, ref)`
- **method** `World findParentHubWorld(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _private_
- **ctor** `getActiveHubInstance(parentWorld)`
- **ctor** `getOrSpawnHubInstance(parentWorld, hubConfig, returnPoint)`
- **ctor** `getSpawnProvider()`
- **method** `public HubCommand()`
- **ctor** `if(parentWorld == null)`
- **ctor** `if(parentWorld != null)`
- **ctor** `sendMessage(MESSAGE_NOT_IN_HUB_WORLD)`
- **ctor** `sendMessage(MESSAGE_NOT_IN_HUB_WORLD)`
- **ctor** `sendMessage(MESSAGE_ALREADY_IN_HUB)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("hub", "server.commands.hub.desc")`
- **method** `new Transform()`
- **ctor** `translation("server.commands.hub.notInHubWorld")`
- **ctor** `translation("server.commands.hub.alreadyInHub")`

