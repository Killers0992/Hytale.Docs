# server/core/command/commands/utility/sound/SoundPlay3DCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/utility/sound/SoundPlay3DCommand.java`

## Types

### class `SoundPlay3DCommand`

```java
public class SoundPlay3DCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `FlagArg allFlag`  
  _final_
- `Vector3d basePosition`
- `Vector3i blockPosition`
- `DefaultArg<SoundCategory> categoryArg`  
  _final_
- `RequiredArg<RelativeVector3i> positionArg`  
  _final_
- `RelativeVector3i relativePosition`
- `SoundCategory soundCategory`
- `SoundEvent soundEvent`
- `RequiredArg<SoundEvent> soundEventArg`  
  _final_
- `int soundEventIndex`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addAliases(new String[] { "play3d" })`
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **method** `public SoundPlay3DCommand()`
- **ctor** `super("3d", "server.commands.sound.3d.desc")`
- **ctor** `withFlagArg("all", "server.commands.sound.all.desc")`
- **ctor** `withRequiredArg("position", "server.commands.sound.play3d.position.desc", ArgTypes.RELATIVE_VECTOR3I)`

