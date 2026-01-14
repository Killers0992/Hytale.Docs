# server/core/modules/entity/player/PlayerItemEntityPickupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerItemEntityPickupSystem.java`

## Types

### class `PlayerItemEntityPickupSystem`

```java
public class PlayerItemEntityPickupSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `InteractionChain chain`
- `InteractionContext context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `DespawnComponent despawnComponent`
- `double distance`
- `return false`
- `Holder<EntityStore> holder`
- `InteractionManager> interactionManagerType`
- `String interactions`
- `Item item`
- `ItemComponent itemComponent`
- `ItemComponent> itemComponentType`
- `ItemContainer itemContainer`
- `Vector3d itemEntityPosition`
- `Ref<EntityStore> itemRef`
- `ItemStack itemStack`
- `float newLifetime`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `Holder<EntityStore> pickupItemHolder`
- `float pickupRadius`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettings`
- `EntityStore>> playerSpatialComponent`
- `EntityStore> playerSpatialResource`
- `int quantity`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> reference`
- `ItemStack remainder`
- `SpatialStructure<Ref<EntityStore>> spatialStructure`
- `InteractionManager targetInteractionManagerComponent`
- `Ref<EntityStore> targetPlayerRef`
- `ObjectList<Ref<EntityStore>> targetPlayerRefs`
- `Vector3d targetPosition`
- `Ref<EntityStore> targetRef`
- `TransformComponent targetTransformComponent`
- `TimeResource timeResource`
- `ItemStackTransaction transaction`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `addEntity(pickupItemHolder, AddReason.SPAWN)`
- **ctor** `addItemStack(itemStack)`
- **ctor** `closest(itemEntityPosition)`
- **ctor** `defaults()`
- **ctor** `distanceTo(itemEntityPosition)`
- **ctor** `executeChain(reference, commandBuffer, chain)`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = targetPlayerRefs.iterator()`
- **ctor** `get(InteractionType.Pickup)`
- **ctor** `getComponent(index, this.itemComponentType)`
- **ctor** `getComponent(targetRef, this.interactionManagerType)`
- **ctor** `getComponent(targetPlayerRef, this.playerComponentType)`
- **ctor** `getContainerForItemPickup(item, playerSettings)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getInteractionManagerComponent()`
- **ctor** `getItem()`
- **ctor** `getItemStack()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getQuantity()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getRemainder()`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getSpatialStructure()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `if(interactions != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `next()`
- **method** `public PlayerItemEntityPickupSystem(@Nonnull ComponentType<EntityStore, ItemComponent> itemComponentType, @Nonnull ComponentType<EntityStore, Player> playerComponentType, @Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `putMetaObject(Interaction.TARGET_ENTITY, reference)`
- **ctor** `removeEntity(reference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(itemRef, RemoveReason.REMOVE)`
- **ctor** `setItemStack(remainder)`
- **ctor** `setRemovedByPlayerPickup(true)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

