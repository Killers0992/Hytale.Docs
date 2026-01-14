# builtin/portals/commands/voidevent/StartVoidEventCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/commands/voidevent/StartVoidEventCommand.java`

## Types

### class `StartVoidEventCommand`

```java
public class StartVoidEventCommand extends AbstractWorldCommand
```

#### Fields

- `GameplayConfig gameplayConfig`
- `String HARDCODED_GAMEPLAY_CONFIG`  
  _final_
- `String HARDCODED_PORTAL_TYPE`  
  _final_
- `FlagArg overrideWorld`  
  _final_
- `PortalGameplayConfig portalGameplayConfig`
- `PortalWorld portalWorld`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(PortalGameplayConfig.class)`
- **ctor** `getAsset("Portal")`
- **ctor** `if(portalGameplayConfig == null)`
- **ctor** `setGameplayConfig("Portal")`
- **ctor** `setRemainingSeconds(world, 1.0D)`
- **method** `public StartVoidEventCommand()`
- **ctor** `super("start", "server.commands.voidevent.start.desc")`
- **ctor** `withFlagArg("override", "server.commands.voidevent.start.overrideArg")`

