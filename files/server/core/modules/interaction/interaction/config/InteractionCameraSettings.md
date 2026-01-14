# server/core/modules/interaction/interaction/config/InteractionCameraSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/InteractionCameraSettings.java`

## Types

### class `InteractionCameraSettings`

```java
public class InteractionCameraSettings implements NetworkSerializable<InteractionCameraSettings> /* */
```

#### Fields

- `BuilderCodec<InteractionCameraSettings> CODEC`  
  _final_
- `BuilderCodec<InteractionCamera> CODEC`  
  _final_
- `InteractionCamera[] firstPerson`  
  _private_
- `int i`
- `int i`
- `float lastTime`
- `InteractionCameraSettings packet`
- `return packet`
- `com.hypixel.hytale.protocol.InteractionCamera packet`
- `return packet`
- `Vector3f position`  
  _private_
- `Direction rotation`  
  _private_
- `InteractionCamera[] thirdPerson`  
  _private_
- `float time`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `fail("Camera entry with time: " + entry.time + " conflicts with another entry")`
- **ctor** `for(InteractionCamera entry : interactionCameras)`
- **ctor** `for(int i = 0; i < this.firstPerson.length; i++)`
- **ctor** `for(int i = 0; i < this.thirdPerson.length; i++)`
- **method** `LegacyValidator<InteractionCamera[]> getInteractionCameraValidator()`  
  _static_
- **ctor** `if(interactionCameras == null)`
- **ctor** `if(entry.time <= lastTime)`
- **ctor** `if(this.firstPerson != null)`
- **ctor** `if(this.thirdPerson != null)`
- **ctor** `InteractionCamera()`
- **method** `new InteractionCameraSettings()`
- **method** `InteractionCameraSettings toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `com.hypixel.hytale.protocol.InteractionCamera toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

### class `InteractionCamera`

```java
static class InteractionCamera implements NetworkSerializable<com.hypixel.hytale.protocol.InteractionCamera> /* */
```

#### Fields

- `BuilderCodec<InteractionCamera> CODEC`  
  _final_
- `com.hypixel.hytale.protocol.InteractionCamera packet`
- `return packet`
- `Vector3f position`  
  _private_
- `Direction rotation`  
  _private_
- `float time`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `InteractionCamera()`
- **method** `com.hypixel.hytale.protocol.InteractionCamera toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`

