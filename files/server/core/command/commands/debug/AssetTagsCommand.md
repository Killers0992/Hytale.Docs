# server/core/command/commands/debug/AssetTagsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/AssetTagsCommand.java`

## Types

### class `AssetTagsCommand`

```java
public class AssetTagsCommand extends CommandBase
```

#### Fields

- `String assetClass`
- `?> assetMap`
- `?> assetMapWithIndexes`
- `RequiredArg<String> classArg`  
  _final_
- `Set<Message> indexesForTag`
- `Set<Message> keysForTag`
- `Message MESSAGE_COMMANDS_ASSETS_TAGS_TAG_NOT_FOUND`  
  _final_
- `String simpleName`
- `String tag`
- `RequiredArg<String> tagArg`  
  _final_
- `int tagIndex`

#### Methods / Constructors

- **method** `public AssetTagsCommand()`
- **method** `void executeSync(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getAssetMap()`
- **ctor** `getSimpleName()`
- **ctor** `getTagIndex(tag)`
- **ctor** `if(tagIndex == Integer.MIN_VALUE)`
- **ctor** `if(assetMap instanceof AssetMapWithIndexes)`
- **ctor** `super("tags", "server.commands.assets.tags.desc")`
- **ctor** `translation("server.commands.assets.tags.tagNotFound")`

