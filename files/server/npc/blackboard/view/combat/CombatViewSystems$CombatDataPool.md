# server/npc/blackboard/view/combat/CombatViewSystems$CombatDataPool.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems$CombatDataPool.java`

## Types

### class `CombatDataPool`

```java
public class CombatDataPool implements Resource<EntityStore> /* */
```

#### Fields

- `ArrayDeque<InterpretedCombatData> combatDataPool`  
  _final_

#### Methods / Constructors

- **method** `Resource<EntityStore> clone()`  
  _public_
- **method** `new CombatDataPool()`
- **ctor** `getCombatDataPoolResourceType()`
- **method** `InterpretedCombatData getEmptyCombatData()`  
  _public_
- **method** `CombatDataPool> getResourceType()`
- **method** `new InterpretedCombatData()`
- **ctor** `poll()`
- **ctor** `push(combatData)`
- **method** `void releaseCombatData(@Nonnull InterpretedCombatData combatData)`  
  _public_

