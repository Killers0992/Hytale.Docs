# server/core/asset/type/particle/commands/ParticleSpawnCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/commands/ParticleSpawnCommand.java`

## Types

### class `ParticleSpawnCommand`

```java
public class ParticleSpawnCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `ParticleSystem particleSystem`
- `RequiredArg<ParticleSystem> particleSystemArg`  
  _final_
- `Player playerComponent`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `ObjectList<Ref<EntityStore>> results`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPosition()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `public ParticleSpawnCommand()`
- **method** `public ParticleSpawnPageCommand()`
- **ctor** `super("spawn", "server.commands.particle.spawn.desc")`
- **ctor** `super("server.commands.particle.spawn.page.desc")`

### class `ParticleSpawnPageCommand`

```java
static class ParticleSpawnPageCommand extends AbstractTargetPlayerCommand /* */
```

#### Fields

- `Player playerComponent`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nullable Ref<EntityStore> sourceRef, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `public ParticleSpawnPageCommand()`
- **ctor** `super("server.commands.particle.spawn.page.desc")`

