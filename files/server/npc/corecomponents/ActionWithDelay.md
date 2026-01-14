# server/npc/corecomponents/ActionWithDelay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/ActionWithDelay.java`

## Types

### class `ActionWithDelay`

```java
abstract class ActionWithDelay extends ActionBase /* */
```

#### Fields

- `double delay`  
  _private_
- `double[] delayRange`  
  _final_
- `boolean isDelaying`  
  _private_
- `return true`

#### Methods / Constructors

- **method** `public ActionWithDelay(@Nonnull BuilderActionWithDelay builder, @Nonnull BuilderSupport support)`
- **method** `void clearDelay()`  
  _protected_
- **ctor** `getDelayRange(support)`
- **method** `boolean isDelaying()`  
  _protected_
- **method** `boolean isDelayPrepared()`  
  _protected_
- **method** `void prepareDelay()`  
  _protected_
- **method** `boolean processDelay(float dt)`  
  _public_
- **ctor** `randomRange(this.delayRange)`
- **ctor** `return(this.delay > 0.0D)`
- **method** `void startDelay(@Nonnull EntitySupport support)`  
  _protected_

