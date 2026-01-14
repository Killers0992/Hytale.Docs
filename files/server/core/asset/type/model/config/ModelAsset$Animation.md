# server/core/asset/type/model/config/ModelAsset$Animation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/ModelAsset$Animation.java`

## Types

### class `Animation`

```java
public class Animation
```

#### Fields

- `String animation`  
  _protected_
- `float blendingDuration`  
  _protected_
- `BuilderCodec<Animation> CODEC`  
  _final_
- `int[] footstepIntervals`  
  _protected_
- `boolean looping`  
  _protected_
- `com.hypixel.hytale.protocol.Animation packet`
- `return packet`
- `int passiveLoopCount`  
  _protected_
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `float speed`  
  _protected_
- `float weight`  
  _protected_

#### Methods / Constructors

- **method** `public Animation(String id, String animation, float speed, float blendingDuration, boolean looping, float weight, int[] footstepIntervals, String soundEventId)`
- **ctor** `Animation()`
- **method** `protected Animation()`
- **ctor** `build()`
- **method** `String getAnimation()`  
  _public_
- **method** `float getBlendingDuration()`  
  _public_
- **ctor** `getIndex(this.soundEventId)`
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **method** `float getSpeed()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.soundEventId != null)`
- **method** `boolean isLooping()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `com.hypixel.hytale.protocol.Animation toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

