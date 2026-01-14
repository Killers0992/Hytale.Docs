# server/core/modules/interaction/interaction/config/server/LaunchProjectileInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/LaunchProjectileInteraction.java`

## Types

### class `LaunchProjectileInteraction`

```java
public class LaunchProjectileInteraction extends SimpleInstantInteraction implements BallisticDataProvider
```

#### Fields

- `LivingEntity attackerLivingEntity`
- `Ref<EntityStore> attackerRef`
- `UUID attackerUuid`
- `UUIDComponent attackerUuidComponent`
- `BrokenPenalties brokenPenalties`
- `BuilderCodec<LaunchProjectileInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Entity entity`
- `Holder<EntityStore> holder`
- `Inventory inventory`
- `Item item`
- `ItemStack itemInHand`
- `Vector3d lookPosition`
- `Vector3f lookRotation`
- `Transform lookVec`
- `ProjectileComponent projectileComponent`
- `String projectileId`  
  _protected_
- `ItemContainer section`
- `TimeResource timeResource`
- `World world`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `assembleDefaultProjectile(timeResource, this.projectileId, lookPosition, lookRotation)`
- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getAsset(this.projectileId)`
- **method** `BallisticData getBallisticData()`  
  _public_
- **ctor** `getBrokenPenalties()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getHeldItem()`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getPosition()`
- **method** `String getProjectileId()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(section != null)`
- **ctor** `initialize()`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_

