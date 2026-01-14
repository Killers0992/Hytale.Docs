# server/core/command/commands/utility/sound/SoundPlay2DCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/sound/SoundPlay2DCommand.java`

## Types

### class `SoundPlay2DCommand`

```java
public class SoundPlay2DCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `FlagArg allFlag`  
  _final_
- `DefaultArg<SoundCategory> categoryArg`  
  _final_
- `SoundCategory soundCategory`
- `SoundEvent soundEvent`
- `RequiredArg<SoundEvent> soundEventArg`  
  _final_
- `int soundEventIndex`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "play" })`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `public SoundPlay2DCommand()`
- **ctor** `super("2d", "server.commands.sound.2d.desc")`
- **ctor** `withFlagArg("all", "server.commands.sound.all.desc")`

