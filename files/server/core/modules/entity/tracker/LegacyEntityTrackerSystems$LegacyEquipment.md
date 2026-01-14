# server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyEquipment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyEquipment.java`

## Types

### class `LegacyEquipment`

```java
public class LegacyEquipment extends EntityTickingSystem<EntityStore> /* */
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

