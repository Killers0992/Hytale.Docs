# server/core/modules/entity/tracker/LegacyEntityTrackerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/LegacyEntityTrackerSystems.java`

## Types

### class `LegacyEntityTrackerSystems`

```java
public class LegacyEntityTrackerSystems
```

#### Fields

- `ItemContainer armor`
- `ItemContainer armor`
- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `PlayerSkinComponent component`
- `EntityTrackerSystems.EntityViewer> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `EntityTrackerSystems.Visible> componentType`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate`
- `ComponentUpdate componentUpdate1`
- `ComponentUpdate componentUpdate2`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double distanceSq`
- `EffectControllerComponent effectControllerComponent`
- `LivingEntity entity`
- `Entity entity`
- `LivingEntity entity`
- `double ENTITY_LOD_RATIO`  
  _static_
- `double ENTITY_LOD_RATIO_DEFAULT`  
  _final_
- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `EntityScaleComponent entityScaleComponent`
- `EntityUpdate entityUpdate`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `return false`
- `HeadRotation headRotationComponent`
- `Inventory inventory`
- `Inventory inventory`
- `ItemStack itemInHand`
- `ItemStack itemInHand`
- `Iterator<Ref<EntityStore>> iterator`
- `Iterator<Ref<EntityStore>> iterator`
- `ObjectArrayList<ComponentUpdate> list`
- `double maximumThickness`
- `ModelComponent modelComponent`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `boolean modelOutdated`
- `Nameplate nameplateComponent`
- `TransformComponent otherTransformComponent`
- `PlayerSettings> playerSettingsComponentType`
- `PlayerSkinComponent> playerSkinComponentComponentType`
- `Vector3d position`
- `PredictedProjectile predictionComponent`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `boolean scaleOutdated`
- `PlayerSettings settings`
- `EntityStatMap statMapComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `ItemStack utilityItem`
- `ItemStack utilityItem`
- `EntityTrackerSystems.EntityViewer viewer`
- `Ref<EntityStore> viewerRef`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `World world`

#### Methods / Constructors

- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate)`
- **ctor** `add(componentUpdate1)`
- **ctor** `add(componentUpdate1)`
- **ctor** `add(componentUpdate2)`
- **ctor** `add(update)`
- **ctor** `add(update)`
- **ctor** `add(update)`
- **method** `boolean canHideEntities(Entity entity, @Nonnull PlayerSettings settings)`  
  _static_
- **method** `boolean clear(@Nonnull Player player, @Nonnull Holder<EntityStore> holder)`  
  _static_
- **ctor** `clear()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `createInitUpdate(true)`
- **ctor** `createInitUpdates()`
- **ctor** `defaults()`
- **ctor** `distanceSquaredTo(position)`
- **method** `new EntityUpdate()`
- **method** `new Equipment()`
- **method** `new Equipment()`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getArmor()`
- **ctor** `getArmor()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(ref, this.boundingBoxComponentType)`
- **ctor** `getComponent(index, this.playerSettingsComponentType)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.modelComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEntity(index, archetypeChunk)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **ctor** `getItemInHand()`
- **ctor** `getMaximumThickness()`
- **ctor** `getNetworkId()`
- **ctor** `getPlayerSettingsComponentType()`
- **ctor** `getPlayerSkin()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getScale()`
- **ctor** `getScale()`
- **ctor** `getText()`
- **ctor** `getUtilityItem()`
- **ctor** `getUtilityItem()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(nameplateComponent != null)`
- **ctor** `if(predictionComponent != null)`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(maximumThickness < ENTITY_LOD_RATIO * distanceSq)`
- **ctor** `if(settings == null)`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(modelOutdated || scaleOutdated)`
- **method** `new IllegalArgumentException("Not EntityViewer")`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyEntityModel(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **method** `public LegacyEntitySkin(ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, ComponentType<EntityStore, PlayerSkinComponent> playerSkinComponentComponentType)`
- **method** `public LegacyEquipment(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **method** `public LegacyHideFromEntity(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType)`
- **method** `public LegacyLODCull(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `new ModelTransform()`
- **method** `new Nameplate()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `new ObjectArrayList()`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nullable ModelComponent model, float entityScale, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nonnull PlayerSkinComponent component, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `remove()`
- **ctor** `remove()`
- **method** `void sendPlayerSelf(@Nonnull Ref<EntityStore> viewerRef, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `toArray(x$0 -> new ComponentUpdate[x$0])`

### class `LegacyLODCull`

```java
static class LegacyLODCull extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double distanceSq`
- `double ENTITY_LOD_RATIO`  
  _static_
- `double ENTITY_LOD_RATIO_DEFAULT`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `Iterator<Ref<EntityStore>> iterator`
- `double maximumThickness`
- `TransformComponent otherTransformComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `distanceSquaredTo(position)`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(ref, this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getMaximumThickness()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(maximumThickness < ENTITY_LOD_RATIO * distanceSq)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyLODCull(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `LegacyHideFromEntity`

```java
static class LegacyHideFromEntity extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Entity entity`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `Iterator<Ref<EntityStore>> iterator`
- `PlayerSettings> playerSettingsComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `PlayerSettings settings`
- `Ref<EntityStore> viewerRef`

#### Methods / Constructors

- **method** `boolean canHideEntities(Entity entity, @Nonnull PlayerSettings settings)`  
  _static_
- **ctor** `defaults()`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.playerSettingsComponentType)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPlayerSettingsComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `hasNext()`
- **ctor** `if(settings == null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyHideFromEntity(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `LegacyEntityModel`

```java
static class LegacyEntityModel extends EntityTickingSystem<EntityStore>
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `boolean modelOutdated`
- `Query<EntityStore> query`  
  _final_
- `boolean scaleOutdated`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.modelComponentType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getScale()`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(modelOutdated || scaleOutdated)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyEntityModel(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nullable ModelComponent model, float entityScale, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `LegacyEntitySkin`

```java
static class LegacyEntitySkin extends EntityTickingSystem<EntityStore>
```

#### Fields

- `PlayerSkinComponent> playerSkinComponentComponentType`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPlayerSkin()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyEntitySkin(ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, ComponentType<EntityStore, PlayerSkinComponent> playerSkinComponentComponentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nonnull PlayerSkinComponent component, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `LegacyEquipment`

```java
static class LegacyEquipment extends EntityTickingSystem<EntityStore>
```

#### Fields

- `ItemContainer armor`
- `EntityTrackerSystems.Visible> componentType`
- `LivingEntity entity`
- `Inventory inventory`
- `ItemStack itemInHand`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `ItemStack utilityItem`
- `EntityTrackerSystems.Visible visibleComponent`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `new Equipment()`
- **ctor** `getArmor()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getEntity(index, archetypeChunk)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUtilityItem()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyEquipment(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull LivingEntity entity, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

