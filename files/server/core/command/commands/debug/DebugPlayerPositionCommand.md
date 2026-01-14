# server/core/command/commands/debug/DebugPlayerPositionCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/commands/debug/DebugPlayerPositionCommand.java`

## Types

### class `DebugPlayerPositionCommand`

```java
public class DebugPlayerPositionCommand extends AbstractPlayerCommand
```

#### Fields

- `Vector3f blue`
- `String fmt`
- `Vector3f headRotation`
- `Message message`
- `PendingTeleport pendingTeleport`
- `String pendingTeleportFmt`
- `Teleport teleport`
- `String teleportFmt`
- `Transform transform`

#### Methods / Constructors

- **method** `public DebugPlayerPositionCommand()`
- **method** `void execute(@NonNullDecl CommandContext context, @NonNullDecl Store<EntityStore> store, @NonNullDecl Ref<EntityStore> ref, @NonNullDecl PlayerRef playerRef, @NonNullDecl World world)`  
  _protected_
- **method** `String fmtDegrees(float radians)`  
  _static_
- **method** `String fmtPos(Vector3d vector)`  
  _static_
- **method** `String fmtRot(Vector3f vector)`  
  _static_
- **ctor** `getRotation()`
- **ctor** `getTransform()`
- **ctor** `param("pendingTeleport", pendingTeleportFmt)`
- **ctor** `sendMessage(message)`
- **ctor** `super("debugplayerposition", "server.commands.debugplayerposition.desc")`
- **method** `new Vector3f(0.137F, 0.867F, 0.882F)`

