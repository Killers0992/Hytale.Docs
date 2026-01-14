# server/core/asset/type/model/config/ModelAsset$AnimationSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/ModelAsset$AnimationSet.java`

## Types

### class `AnimationSet`

```java
public class AnimationSet
```

#### Fields

- `ModelAsset.Animation[] animations`  
  _protected_
- `BuilderCodec<AnimationSet> CODEC`  
  _final_
- `Rangef DEFAULT_NEXT_ANIMATION_DELAY`  
  _final_
- `Rangef nextAnimationDelay`  
  _protected_
- `com.hypixel.hytale.protocol.AnimationSet packet`
- `return packet`

#### Methods / Constructors

- **method** `public AnimationSet(ModelAsset.Animation[] animations, Rangef nextAnimationDelay)`
- **ctor** `AnimationSet()`
- **method** `public AnimationSet()`
- **ctor** `build()`
- **method** `ModelAsset.Animation[] getAnimations()`  
  _public_
- **method** `Rangef getNextAnimationDelay()`  
  _public_
- **method** `new Rangef(2.0F, 10.0F)`
- **method** `com.hypixel.hytale.protocol.AnimationSet toPacket(String id)`  
  _public_
- **method** `String toString()`  
  _public_

