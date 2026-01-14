# server/npc/corecomponents/world/SensorBlockChange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorBlockChange.java`

## Types

### class `SensorBlockChange`

```java
public class SensorBlockChange extends SensorEvent
```

#### Fields

- `PlayerBlockEventSupport blockEventSupportComponent`
- `NPCBlockEventSupport blockEventSupportComponent`
- `int blockSet`
- `return null`
- `return null`
- `Vector3d position`
- `Vector3d position`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `BlockEventType type`

#### Methods / Constructors

- **ctor** `getBlockEventSlot(type, blockSet, this.range, true)`
- **ctor** `getBlockEventSlot(type, blockSet, this.range, false)`
- **ctor** `getBlockEventSlot(type, blockSet, this.range, true)`
- **ctor** `getBlockEventSlot(type, blockSet, this.range, false)`
- **ctor** `getBlockSet(support)`
- **ctor** `getComponent(parent, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(parent, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getEventType(support)`
- **method** `Ref<EntityStore> getNpcTarget(@Nonnull Ref<EntityStore> parent, @Nonnull Store<EntityStore> store)`  
  _protected_
- **method** `Ref<EntityStore> getPlayerTarget(@Nonnull Ref<EntityStore> parent, @Nonnull Store<EntityStore> store)`  
  _protected_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `pollMessage(this.playerEventMessageSlot)`
- **ctor** `pollMessage(this.npcEventMessageSlot)`
- **method** `public SensorBlockChange(@Nonnull BuilderSensorBlockChange builder, @Nonnull BuilderSupport support)`
- **ctor** `switch(this.searchType)`

