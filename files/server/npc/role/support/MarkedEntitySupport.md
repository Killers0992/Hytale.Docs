# server/npc/role/support/MarkedEntitySupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/MarkedEntitySupport.java`

## Types

### class `MarkedEntitySupport`

```java
public class MarkedEntitySupport
```

#### Fields

- `String DEFAULT_TARGET_SLOT`  
  _final_
- `int defaultTargetSlot`  
  _protected_
- `Object2IntMap<String> EMPTY_TARGET_SLOT_MAP`  
  _final_
- `Ref<EntityStore>[] entityTargets`  
  _protected_
- `return false`
- `Ref<EntityStore> flockReference`
- `int i`
- `NPCEntity> NPC_COMPONENT_TYPE`
- `NPCEntity npcComponent`
- `return null`
- `return null`
- `NPCEntity parent`  
  _final_
- `Ref<EntityStore> parentRef`
- `Ref<EntityStore> ref`
- `int slot`
- `int slot`
- `int slot`
- `int slot`
- `Object2IntMap<String> slotMappings`
- `Int2ObjectMap<String> slotToNameMap`  
  _protected_
- `Vector3d[] storedPositions`  
  _protected_
- `Object2IntMap<String> targetSlotMappings`  
  _protected_
- `int targetSlotToIgnoreForAvoidance`  
  _protected_

#### Methods / Constructors

- **ctor** `allocatePositionSlots()`
- **method** `void clearMarkedEntity(int targetSlot)`  
  _public_
- **ctor** `clearMarkedEntity(targetSlot)`
- **ctor** `clearMarkedEntity(i)`
- **ctor** `defaultReturnValue(-2147483648)`
- **method** `void flockSetTarget(@Nonnull String targetSlot, @Nullable Ref<EntityStore> targetRef, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `get(slot)`
- **ctor** `getComponent(member, NPC_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Ref<EntityStore>[] getEntityTargets()`  
  _public_
- **ctor** `getInt("LockedTarget")`
- **ctor** `getInt(targetSlot)`
- **ctor** `getInt(targetSlot)`
- **ctor** `getInt(targetSlot)`
- **method** `Ref<EntityStore> getMarkedEntityRef(String targetSlot)`  
  _public_
- **method** `return getMarkedEntityRef(slot)`
- **method** `Ref<EntityStore> getMarkedEntityRef(int targetSlot)`  
  _public_
- **method** `return getMarkedEntityRef(slot)`
- **method** `int getMarkedEntitySlotCount()`  
  _public_
- **ctor** `getReference()`
- **method** `String getSlotName(int slot)`  
  _public_
- **method** `Vector3d getStoredPosition(int slot)`  
  _public_
- **method** `Ref<EntityStore> getTargetReferenceToIgnoreForAvoidance()`  
  _public_
- **ctor** `getTargetSlotMappings()`
- **ctor** `getTargetSlotToNameMap()`
- **method** `boolean hasMarkedEntity(@Nonnull Ref<EntityStore> entityReference, int targetSlot)`  
  _public_
- **method** `boolean hasMarkedEntityInSlot(String targetSlot)`  
  _public_
- **method** `return hasMarkedEntityInSlot(slot)`
- **method** `boolean hasMarkedEntityInSlot(int targetSlot)`  
  _public_
- **ctor** `if(slotMappings != null)`
- **ctor** `if(slot >= 0)`
- **method** `public MarkedEntitySupport(NPCEntity parent)`
- **method** `new Object2IntOpenHashMap(0)`
- **ctor** `onFlockSetTarget(_targetSlot, _target)`
- **method** `void postRoleBuilder(@Nonnull BuilderSupport support)`  
  _public_
- **method** `void setMarkedEntity(String targetSlot, Ref<EntityStore> target)`  
  _public_
- **ctor** `setMarkedEntity(slot, target)`
- **method** `void setMarkedEntity(int targetSlot, @Nullable Ref<EntityStore> target)`  
  _public_
- **method** `void setTargetSlotToIgnoreForAvoidance(int targetSlotToIgnoreForAvoidance)`  
  _public_
- **method** `void unloaded()`  
  _public_

