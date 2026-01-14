# server/core/command/commands/debug/VersionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/VersionCommand.java`

## Types

### class `VersionCommand`

```java
public class VersionCommand extends CommandBase /* */
```

#### Fields

- `Message MESSAGE_RESPONSE`  
  _final_
- `Message MESSAGE_RESPONSE_WITH_ENV`  
  _final_
- `String patchline`
- `String version`

#### Methods / Constructors

- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getImplementationVersion()`
- **ctor** `getPatchline()`
- **ctor** `super("version", "Displays version information about the currently running server")`
- **ctor** `translation("server.commands.version.response")`
- **ctor** `translation("server.commands.version.response.withEnvironment")`
- **method** `public VersionCommand()`

