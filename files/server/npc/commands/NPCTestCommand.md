# server/npc/commands/NPCTestCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCTestCommand.java`

## Types

### class `NPCTestCommand`

```java
public class NPCTestCommand extends AbstractCommandCollection /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `CollisionResult collisionResult`
- `float eyeHeight`
- `Model model`
- `ModelComponent modelComponent`
- `NPCPlugin npcPlugin`
- `Box playerCollider`
- `Player playerComponent`
- `Vector3d position`
- `PositionProbeAir probeAir`
- `PositionProbeWater probeWater`
- `boolean testAir`
- `boolean testWater`
- `String text`
- `TransformComponent transformComponent`
- `boolean validatePosition`

#### Methods / Constructors

- **method** `new CollisionResult()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get()`
- **ctor** `getBoundingBox()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **method** `public NPCTestCommand()`
- **method** `new PositionProbeAir()`
- **method** `new PositionProbeWater()`
- **method** `public ProbeTestCommand()`
- **ctor** `super("test", "server.commands.npc.test.desc")`
- **ctor** `super("probe", "server.commands.npc.test.probe.desc")`
- **ctor** `valueOf(probeAir)`
- **ctor** `valueOf(probeWater)`

### class `ProbeTestCommand`

```java
static class ProbeTestCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `CollisionResult collisionResult`
- `float eyeHeight`
- `Model model`
- `ModelComponent modelComponent`
- `NPCPlugin npcPlugin`
- `Box playerCollider`
- `Player playerComponent`
- `Vector3d position`
- `PositionProbeAir probeAir`
- `PositionProbeWater probeWater`
- `boolean testAir`
- `boolean testWater`
- `String text`
- `TransformComponent transformComponent`
- `boolean validatePosition`

#### Methods / Constructors

- **method** `new CollisionResult()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `get()`
- **ctor** `getBoundingBox()`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **ctor** `log(text)`
- **method** `new PositionProbeAir()`
- **method** `new PositionProbeWater()`
- **method** `public ProbeTestCommand()`
- **ctor** `super("probe", "server.commands.npc.test.probe.desc")`
- **ctor** `valueOf(probeAir)`
- **ctor** `valueOf(probeWater)`

