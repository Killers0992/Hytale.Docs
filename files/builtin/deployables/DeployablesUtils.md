# builtin/deployables/DeployablesUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/DeployablesUtils.java`

## Types

### class `DeployablesUtils`

```java
public class DeployablesUtils
```

#### Fields

- `PlayAnimation animationPacket`
- `PlayAnimation animationPacket`
- `EntityStatType asset`
- `AudioComponent audioComponent`
- `String DEPLOYABLE_MAX_STAT_MODIFIER`  
  _final_
- `DeployableComponent deployableComponent`
- `EntityStatMap entityStatMapComponent`
- `HeadRotation headRotationComponent`
- `HitboxCollisionConfig hitboxCollisionAsset`
- `int hitboxCollisionConfigIndex`
- `Holder<EntityStore> holder`
- `float initialValue`
- `long liveDuration`
- `Model model`
- `Model model`
- `StaticModifier modifier`
- `Vector3d spawnPos`
- `EntityStatValue stat`
- `DeployableConfig.StatConfig statConfig`
- `int statIndex`
- `DeployableConfig.StatConfig> stats`
- `Player targetPlayerComponent`
- `TransformComponent transformComponent`
- `UIComponentList uiCompList`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `new AudioComponent()`
- **ctor** `get(statIndex)`
- **ctor** `getAsset(hitboxCollisionConfigIndex)`
- **ctor** `getAsset(statIndex)`
- **ctor** `getHitboxCollisionConfigIndex()`
- **ctor** `getInitial()`
- **ctor** `getLiveDurationInMillis()`
- **ctor** `getModel()`
- **ctor** `getModel()`
- **ctor** `getStatValues()`
- **ctor** `getValue()`
- **ctor** `if(hitboxCollisionConfigIndex != -1)`
- **ctor** `if(liveDuration > 0L)`
- **ctor** `if(stat == null)`
- **ctor** `if(initialValue == Float.MAX_VALUE)`
- **ctor** `if(localIndex != 0 && targetPlayerComponent != null)`
- **ctor** `maximizeStatValue(statIndex)`
- **ctor** `newHolder()`
- **method** `void playAnimation(@Nonnull Store<EntityStore> store, int networkId, @Nonnull Ref<EntityStore> ref, @Nonnull DeployableConfig config, @Nonnull AnimationSlot animationSlot, @Nullable String itemAnimationsId, @Nonnull String animationId)`  
  _static_
- **method** `new PlayAnimation(networkId, itemAnimationsId, animationId, animationSlot)`
- **method** `new PlayAnimation(networkId, null, null, animationSlot)`
- **ctor** `playSoundEvent2d(ref, localIndex, SoundCategory.SFX, componentAccessor)`
- **ctor** `playSoundEvent3d(worldIndex, SoundCategory.SFX, pos, componentAccessor)`
- **method** `void playSoundEventsAtEntity(@Nonnull Ref<EntityStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor, int localIndex, int worldIndex, @Nonnull Vector3d pos)`  
  _static_
- **ctor** `populateStats(config, entityStatMapComponent)`
- **method** `void populateStats(@Nonnull DeployableConfig config, @Nonnull EntityStatMap entityStatMapComponent)`  
  _static_
- **ctor** `setRotation(rotation)`
- **ctor** `setRotation(rotation)`
- **ctor** `setStatValue(statIndex, initialValue)`
- **method** `Ref<EntityStore> spawnDeployable(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Store<EntityStore> store, @Nonnull DeployableConfig config, @Nonnull Ref<EntityStore> deployerRef, @Nonnull Vector3f position, @Nonnull Vector3f rotation, @Nonnull String spawnFace)`  
  _static_
- **method** `void stopAnimation(@Nonnull Store<EntityStore> store, int networkId, @Nonnull Ref<EntityStore> ref, @Nonnull AnimationSlot animationSlot)`  
  _static_
- **ctor** `update()`
- **ctor** `update()`
- **method** `new Vector3d(position.x, position.y, position.z)`

