# server/core/modules/entity/component/ActiveAnimationComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/ActiveAnimationComponent.java`

## Types

### class `ActiveAnimationComponent`

```java
public class ActiveAnimationComponent implements Component<EntityStore> /* */
```

#### Fields

- `String[] activeAnimations`  
  _final_
- `boolean isNetworkOutdated`  
  _private_
- `boolean temp`
- `return temp`

#### Methods / Constructors

- **method** `public ActiveAnimationComponent(String[] activeAnimations)`
- **method** `new ActiveAnimationComponent(this.activeAnimations)`
- **method** `public ActiveAnimationComponent()`
- **ctor** `arraycopy(activeAnimations, 0, this.activeAnimations, 0, activeAnimations.length)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `boolean consumeNetworkOutdated()`  
  _public_
- **ctor** `getActiveAnimationComponentType()`
- **method** `String[] getActiveAnimations()`  
  _public_
- **method** `ActiveAnimationComponent> getComponentType()`
- **method** `void setPlayingAnimation(AnimationSlot slot, @Nullable String animation)`  
  _public_

