# server/core/entity/entities/player/data/UniqueItemUsagesComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/data/UniqueItemUsagesComponent.java`

## Types

### class `UniqueItemUsagesComponent`

```java
public class UniqueItemUsagesComponent implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<UniqueItemUsagesComponent> CODEC`  
  _final_
- `UniqueItemUsagesComponent component`
- `return component`
- `Set<String> usedUniqueItems`  
  _final_

#### Methods / Constructors

- **ctor** `add(itemId)`
- **ctor** `addAll(playerMemories.usedUniqueItems, usages)`
- **ctor** `addAll(this.usedUniqueItems)`
- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `contains(itemId)`
- **method** `UniqueItemUsagesComponent> getComponentType()`
- **ctor** `getUniqueItemUsagesComponentType()`
- **method** `boolean hasUsedUniqueItem(String itemId)`  
  _public_
- **method** `void recordUniqueItemUsage(String itemId)`  
  _public_
- **method** `new UniqueItemUsagesComponent()`

