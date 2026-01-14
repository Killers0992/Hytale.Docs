# server/core/modules/entity/stamina/SprintStaminaRegenDelay.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/stamina/SprintStaminaRegenDelay.java`

## Types

### class `SprintStaminaRegenDelay`

```java
public class SprintStaminaRegenDelay implements Resource<EntityStore> /* */
```

#### Fields

- `AtomicInteger ASSET_VALIDATION_STATE`  
  _final_
- `int statIndex`  
  _protected_
- `float statValue`  
  _protected_
- `int validationState`  
  _protected_

#### Methods / Constructors

- **method** `new AtomicInteger(0)`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `get()`
- **method** `int getIndex()`  
  _public_
- **method** `SprintStaminaRegenDelay> getResourceType()`
- **ctor** `getSprintRegenDelayResourceType()`
- **method** `float getValue()`  
  _public_
- **method** `boolean hasDelay()`  
  _public_
- **ctor** `incrementAndGet()`
- **method** `void invalidateResources()`  
  _static_
- **method** `void markEmpty()`  
  _public_
- **ctor** `return(this.statIndex != 0 && this.statValue < 0.0F)`
- **method** `public SprintStaminaRegenDelay(@Nonnull SprintStaminaRegenDelay other)`
- **method** `new SprintStaminaRegenDelay(this)`
- **method** `public SprintStaminaRegenDelay()`
- **method** `String toString()`  
  _public_
- **ctor** `update(0, 0.0F)`
- **method** `void update(int statIndex, float statValue)`  
  _public_
- **method** `boolean validate()`  
  _public_

