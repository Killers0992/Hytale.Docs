# server/core/modules/entitystats/asset/modifier/RegeneratingModifier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/modifier/RegeneratingModifier.java`

## Types

### class `RegeneratingModifier`

```java
public class RegeneratingModifier
```

#### Fields

- `float amount`  
  _protected_
- `BuilderCodec<RegeneratingModifier> CODEC`  
  _final_
- `Condition[] conditions`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getModifier(ComponentAccessor<EntityStore> store, Ref<EntityStore> ref, Instant currentTime)`  
  _public_
- **method** `protected RegeneratingModifier()`
- **method** `public RegeneratingModifier(Condition[] conditions, float amount)`
- **method** `String toString()`  
  _public_

