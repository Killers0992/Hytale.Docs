# server/core/command/commands/debug/TagPatternCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/TagPatternCommand.java`

## Types

### class `TagPatternCommand`

```java
public class TagPatternCommand extends CommandBase /* */
```

#### Fields

- `BlockType blockType`
- `RequiredArg<BlockType> blockTypeArg`  
  _final_
- `boolean result`
- `SingleArgumentType<TagPattern> TAG_PATTERN_ARG_TYPE`  
  _final_
- `TagPattern tagPattern`
- `RequiredArg<TagPattern> tagPatternArg`  
  _final_

#### Methods / Constructors

- **method** `new AssetArgumentType("server.commands.parsing.argtype.asset.tagpattern.name", TagPattern.class, "server.commands.parsing.argtype.asset.tagpattern.usage")`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `super("tagpattern", "server.commands.tagpattern.desc")`
- **method** `public TagPatternCommand()`

