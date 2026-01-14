# server/npc/corecomponents/world/SensorBlock.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/world/SensorBlock.java`

## Types

### class `SensorBlock`

```java
public class SensorBlock extends SensorBase
```

#### Fields

- `BlockTypeView blackboard`
- `IBlockPositionData blockData`
- `int blockSet`  
  _final_
- `BlockType blockType`
- `int blockTypeId`
- `Vector3d entityPos`
- `return false`
- `return false`
- `return false`
- `NPCEntity npcComponent`
- `boolean pickRandom`  
  _final_
- `Vector3d position`
- `PositionProvider positionProvider`  
  _final_
- `double range`  
  _final_
- `boolean reserveBlock`  
  _final_
- `ResourceView resourceView`
- `BlockSection section`
- `BlockTarget target`
- `WorldChunk targetChunk`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `World world`
- `double yRange`  
  _final_

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `getAsset(blockTypeId)`
- **ctor** `getBlockSet(support)`
- **ctor** `getBlockType()`
- **ctor** `getBlockTypeBlackboardView(ref, store)`
- **ctor** `getCachedBlockTarget(this.blockSet)`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRange(support)`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getYRange(support)`
- **ctor** `if(targetChunk != null)`
- **ctor** `if(blockData == null)`
- **ctor** `isPickRandom(support)`
- **ctor** `isReserveBlock(support)`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `new PositionProvider()`
- **ctor** `requireBlockTypeBlackboard(this.blockSet)`
- **ctor** `reset(npcComponent)`
- **method** `public SensorBlock(@Nonnull BuilderSensorBlock builder, @Nonnull BuilderSupport support)`
- **ctor** `setFoundBlockType(blockTypeId)`
- **ctor** `setReservationHolder(resourceView)`
- **ctor** `setTarget(position)`
- **ctor** `setTarget(position)`

