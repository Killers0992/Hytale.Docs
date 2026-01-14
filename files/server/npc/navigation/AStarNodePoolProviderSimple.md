# server/npc/navigation/AStarNodePoolProviderSimple.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/navigation/AStarNodePoolProviderSimple.java`

## Types

### class `AStarNodePoolProviderSimple`

```java
public class AStarNodePoolProviderSimple implements AStarNodePoolProvider, Resource<EntityStore> /* */
```

#### Fields

- `Int2ObjectMap<AStarNodePoolSimple> nodePools`  
  _protected_

#### Methods / Constructors

- **method** `new AStarNodePoolProviderSimple()`
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `computeIfAbsent(childNodeCount, AStarNodePoolSimple::new)`
- **ctor** `getAStarNodePoolProviderSimpleResourceType()`
- **method** `AStarNodePool getPool(int childNodeCount)`  
  _public_
- **method** `AStarNodePoolProviderSimple> getResourceType()`
- **method** `new Int2ObjectOpenHashMap()`

