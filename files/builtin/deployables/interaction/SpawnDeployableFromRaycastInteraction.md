# builtin/deployables/interaction/SpawnDeployableFromRaycastInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/interaction/SpawnDeployableFromRaycastInteraction.java`

## Types

### class `SpawnDeployableFromRaycastInteraction`

```java
public class SpawnDeployableFromRaycastInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `Direction attackerRot`
- `InteractionSyncData clientState`
- `BuilderCodec<SpawnDeployableFromRaycastInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `DeployableConfig config`  
  _private_
- `float correctedRaycastDistance`
- `Int2FloatMap.Entry cost`
- `Ref<EntityStore> entityRef`
- `EntityStatMap entityStatMapComponent`
- `Int2FloatMap entityStats`  
  _protected_
- `return false`
- `return false`
- `float maxPlacementDistance`  
  _protected_
- `Vector3f norm`
- `ObjectIterator<Int2FloatMap.Entry> objectIterator`
- `com.hypixel.hytale.protocol.SpawnDeployableFromRaycastInteraction p`
- `Vector3d position`
- `Position raycastHit`
- `Vector3f raycastNormal`
- `Vector3f rot`
- `Vector3f spawnPosition`
- `EntityStatValue stat`
- `Store<EntityStore> store`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `return true`
- `Object2FloatMap<String> unknownEntityStats`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canAfford(@Nonnull Ref<EntityStore> entityRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getOwningEntity()`
- **ctor** `getPosition()`
- **ctor** `getStore()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(this.unknownEntityStats != null)`
- **ctor** `if(raycastHit == null)`
- **ctor** `if(entityStatMapComponent == null)`
- **method** `boolean isSurface(@Nonnull Vector3f normal)`  
  _static_
- **ctor** `iterator()`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `next()`
- **method** `void processConfig()`  
  _private_
- **ctor** `resolveEntityStats(this.unknownEntityStats)`
- **ctor** `SpawnDeployableFromRaycastInteraction()`
- **ctor** `toPacket()`
- **method** `new Vector3f(raycastNormal.x, raycastNormal.y, raycastNormal.z)`
- **method** `new Vector3f(0.0F, attackerRot.yaw, 0.0F)`

