# builtin/ambience/commands/AmbienceEmitterAddCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/commands/AmbienceEmitterAddCommand.java`

## Types

### class `AmbienceEmitterAddCommand`

```java
public class AmbienceEmitterAddCommand extends AbstractPlayerCommand
```

#### Fields

- `AmbientEmitterComponent emitterComponent`
- `Ref<EntityStore> emitterRef`
- `TransformComponent emitterTransform`
- `Holder<EntityStore> holder`
- `boolean looping`
- `Model model`
- `?> SOUND_EVENT_ASSET_TYPE`
- `SoundEvent soundEvent`
- `RequiredArg<SoundEvent> soundEventArg`  
  _final_
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AmbienceEmitterAddCommand()`
- **method** `new AmbientEmitterComponent()`
- **method** `new AssetArgumentType("server.commands.ambience.emitter.add.arg.soundEvent.name", SoundEvent.class, "server.commands.ambience.emitter.add.arg.soundEvent.usage")`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getAmbientEmitterModel()`
- **ctor** `if(!looping)`
- **ctor** `newHolder()`
- **ctor** `super("add", "server.commands.ambience.emitter.add.desc")`

