# builtin/buildertools/commands/EnvironmentCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/commands/EnvironmentCommand.java`

## Types

### class `EnvironmentCommand`

```java
public class EnvironmentCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `Environment environment`
- `RequiredArg<String> environmentArg`  
  _final_
- `String envName`
- `int index`
- `String key`
- `Player playerComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "setenv", "setenvironment" })`
- **method** `public EnvironmentCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAsset(envName)`
- **ctor** `getId()`
- **ctor** `getIndex(key)`
- **ctor** `if(environment == null)`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **ctor** `setPermissionGroup(GameMode.Creative)`
- **ctor** `super("environment", "server.commands.environment.desc")`

