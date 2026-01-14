# server/core/modules/i18n/commands/EnableTmpTagsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/i18n/commands/EnableTmpTagsCommand.java`

## Types

### class `EnableTmpTagsCommand`

```java
public class EnableTmpTagsCommand extends CommandBase
```

#### Fields

- `HytaleServerConfig config`
- `boolean displayTmpTags`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "tmptag", "tmptags", "tmpstring", "tmpstrings", "tmptext" })`
- **method** `public EnableTmpTagsCommand()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `getConfig()`
- **ctor** `isDisplayTmpTagsInStrings()`
- **ctor** `setDisplayTmpTagsInStrings(!displayTmpTags)`
- **ctor** `super("toggletmptags", "server.commands.toggleTmpTags.desc")`

