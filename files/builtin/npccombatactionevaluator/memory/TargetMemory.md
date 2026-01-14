# builtin/npccombatactionevaluator/memory/TargetMemory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/memory/TargetMemory.java`

## Types

### class `TargetMemory`

```java
public class TargetMemory implements Component<EntityStore> /* */
```

#### Fields

- `Ref<EntityStore> closestHostile`  
  _private_
- `Int2FloatOpenHashMap knownFriendlies`  
  _final_
- `List<Ref<EntityStore>> knownFriendliesList`  
  _final_
- `Int2FloatOpenHashMap knownHostiles`  
  _final_
- `List<Ref<EntityStore>> knownHostilesList`  
  _final_
- `float rememberFor`  
  _final_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `defaultReturnValue(-1.0F)`
- **ctor** `defaultReturnValue(-1.0F)`
- **method** `Ref<EntityStore> getClosestHostile()`  
  _public_
- **method** `TargetMemory> getComponentType()`
- **method** `Int2FloatOpenHashMap getKnownFriendlies()`  
  _public_
- **method** `List<Ref<EntityStore>> getKnownFriendliesList()`  
  _public_
- **method** `Int2FloatOpenHashMap getKnownHostiles()`  
  _public_
- **method** `List<Ref<EntityStore>> getKnownHostilesList()`  
  _public_
- **method** `float getRememberFor()`  
  _public_
- **ctor** `getTargetMemoryComponentType()`
- **method** `new Int2FloatOpenHashMap()`
- **method** `new Int2FloatOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void setClosestHostile(Ref<EntityStore> ref)`  
  _public_
- **method** `public TargetMemory(float rememberFor)`
- **method** `new TargetMemory(this.rememberFor)`

