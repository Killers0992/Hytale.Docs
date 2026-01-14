# server/core/modules/entity/damage/DeferredCorpseRemoval.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DeferredCorpseRemoval.java`

## Types

### class `DeferredCorpseRemoval`

```java
public class DeferredCorpseRemoval implements Component<EntityStore> /* */
```

#### Fields

- `double timeRemaining`  
  _protected_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `public DeferredCorpseRemoval(double timeUntilCorpseRemoval)`
- **method** `new DeferredCorpseRemoval(this.timeRemaining)`
- **method** `DeferredCorpseRemoval> getComponentType()`
- **ctor** `getDeferredCorpseRemovalComponentType()`
- **method** `boolean tick(float dt)`  
  _public_

