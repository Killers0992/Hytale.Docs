# server/core/cosmetics/commands/EmoteCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/cosmetics/commands/EmoteCommand.java`

## Types

### class `EmoteCommand`

```java
public class EmoteCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `CosmeticRegistry cosmeticsRegistry`
- `Emote emote`
- `RequiredArg<String> emoteArg`  
  _final_
- `String emoteId`
- `Emote> emotes`

#### Methods / Constructors

- **method** `public EmoteCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(emoteId)`
- **ctor** `getEmotes()`
- **ctor** `getRegistry()`
- **ctor** `if(emote == null)`
- **ctor** `setPermissionGroup(GameMode.Adventure)`
- **ctor** `super("emote", "server.commands.emote.desc")`

