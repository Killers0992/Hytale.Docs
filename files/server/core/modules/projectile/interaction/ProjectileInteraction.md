# server/core/modules/projectile/interaction/ProjectileInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/interaction/ProjectileInteraction.java`

## Types

### class `ProjectileInteraction`

```java
public class ProjectileInteraction extends SimpleInstantInteraction /* */ implements BallisticDataProvider /* */ implements BallisticDataProvider /* */
```

#### Fields

- `InteractionSyncData clientState`
- `BuilderCodec<ProjectileInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `CommandBuffer<EntityStore> commandBuffer`
- `String config`  
  _protected_
- `ProjectileConfig config`
- `ProjectileConfig config`
- `UUID generatedUUID`
- `boolean hasClientState`
- `Vector3f lookVec`
- `Transform lookVec`
- `Transform lookVec`
- `com.hypixel.hytale.protocol.ProjectileInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Vector3f rotation`
- `InteractionSyncData state`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getAsset(this.config)`
- **method** `BallisticData getBallisticData()`  
  _public_
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getCommandBuffer()`
- **method** `ProjectileConfig getConfig()`  
  _public_
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **ctor** `getDirection()`
- **ctor** `getEntity()`
- **ctor** `getEntity()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getState()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(hasClientState)`
- **ctor** `if(config == null)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `ProjectileInteraction()`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `spawnProjectile(generatedUUID, ref, commandBuffer, config, position, direction)`
- **ctor** `toRotation(clientState.attackerRot)`
- **ctor** `toVector3d(clientState.attackerPos)`

