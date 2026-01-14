# server/npc/corecomponents/movement/BodyMotionWanderInRect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/movement/BodyMotionWanderInRect.java`

## Types

### class `BodyMotionWanderInRect`

```java
public class BodyMotionWanderInRect extends BodyMotionWanderBase
```

#### Fields

- `int BOTTOM`  
  _final_
- `int code`
- `return code`
- `double depth`  
  _final_
- `double dx`
- `double dz`
- `int endCode`
- `double endX`
- `double endZ`
- `double halfDepth`  
  _final_
- `double halfWidth`  
  _final_
- `int HORIZONTAL_MASK`  
  _final_
- `Vector3d leash`
- `double leashX`
- `double leashZ`
- `int LEFT`  
  _final_
- `return moveDist`
- `return moveDist`
- `return moveDist`
- `NPCEntity npcComponent`
- `int or`
- `int RIGHT`  
  _final_
- `int startCode`
- `double startX`
- `double startZ`
- `int TOP`  
  _final_
- `int VERTICAL_MASK`  
  _final_
- `double width`  
  _final_

#### Methods / Constructors

- **method** `public BodyMotionWanderInRect(@Nonnull BuilderBodyMotionWanderInRect builder, @Nonnull BuilderSupport builderSupport)`
- **method** `double constrainMove(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull Vector3d probePosition, @Nonnull Vector3d targetPosition, double moveDist, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `double distanceSquared(double x, double z, int sector)`  
  _protected_
- **ctor** `getDepth()`
- **ctor** `getLeashPoint()`
- **ctor** `getWidth()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(startCode != 0)`
- **ctor** `if(x < -this.halfWidth)`
- **method** `else if(x > this.halfWidth)`
- **ctor** `if(z < -this.halfDepth)`
- **method** `else if(z > this.halfDepth)`
- **method** `new IllegalArgumentException("WanderInRect: Constrained X outside of allowed range!")`
- **method** `new IllegalArgumentException("WanderInRect: Constrained Z outside of allowed range!")`
- **ctor** `min(scaleX, scaleZ)`
- **ctor** `sectorCode(endX, endZ)`
- **ctor** `sectorCode(startX, startZ)`
- **method** `int sectorCode(double x, double z)`  
  _protected_
- **ctor** `switch(sector)`

