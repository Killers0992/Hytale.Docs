# server/core/modules/interaction/interaction/config/none/CameraInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/CameraInteraction.java`

## Types

### class `CameraInteraction`

```java
public class CameraInteraction extends SimpleInteraction /* */
```

#### Fields

- `CameraActionType action`  
  _protected_
- `float cameraInteractionTime`  
  _protected_
- `InteractionSyncData clientState`
- `BuilderCodec<CameraInteraction> CODEC`  
  _final_
- `com.hypixel.hytale.protocol.CameraInteraction p`
- `boolean persistCameraState`  
  _protected_
- `CameraPerspectiveType perspective`  
  _protected_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `CameraInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getClientState()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

