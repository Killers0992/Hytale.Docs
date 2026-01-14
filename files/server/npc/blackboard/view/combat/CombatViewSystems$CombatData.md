# server/npc/blackboard/view/combat/CombatViewSystems$CombatData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/combat/CombatViewSystems$CombatData.java`

## Types

### class `CombatData`

```java
public class CombatData implements Component<EntityStore> /* */
```

#### Fields

- `List<InterpretedCombatData> combatData`  
  _final_
- `CombatData data`
- `return data`
- `int i`
- `boolean interpreted`  
  _private_
- `List<InterpretedCombatData> unmodifiableCombatData`  
  _final_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new CombatData()`
- **ctor** `for(int i = 0; i < this.combatData.size()`
- **ctor** `getCombatDataComponentType()`
- **method** `CombatData> getComponentType()`
- **method** `new ObjectArrayList()`
- **ctor** `unmodifiableList(this.combatData)`

