# server/core/modules/entity/repulsion/RepulsionSystems$RepulsionTicker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/repulsion/RepulsionSystems$RepulsionTicker.java`

## Types

### class `RepulsionTicker`

```java
public class RepulsionTicker extends EntityTickingSystem<EntityStore> /* */ implements IVelocityModifyingSystem /* */ implements IVelocityModifyingSystem /* */
```

#### Fields

- `Vector3d addedVelocity`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double distance`
- `Vector2d entityPosition`
- `TransformComponent entityTransformComponent`
- `Velocity entityVelocityComponent`
- `int flip`
- `double force`
- `double fraction`
- `float maxForce`
- `ObjectArrayList objectArrayList`
- `Vector2d position`
- `Vector2d push`
- `Query<EntityStore> query`  
  _final_
- `float radius`
- `RepulsionConfig repulsion`
- `Repulsion repulsionComponent`
- `Repulsion> repulsionComponentType`
- `int repulsionConfigIndex`
- `EntityStore>> spatialComponent`
- `EntityStore> spatialResource`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentComponentType`

#### Methods / Constructors

- **ctor** `addInstruction(addedVelocity, null, ChangeVelocityType.Add)`
- **ctor** `distanceTo(entityPosition)`
- **ctor** `getAsset(repulsionConfigIndex)`
- **ctor** `getComponent(index, this.repulsionComponentType)`
- **ctor** `getComponent(index, this.transformComponentComponentType)`
- **ctor** `getComponent(entityRef, this.transformComponentComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRepulsionConfigIndex()`
- **ctor** `getResource(this.spatialComponent)`
- **ctor** `if(maxForce < 0.0F)`
- **ctor** `max(repulsion.minForce, maxForce * fraction)`
- **ctor** `normalize()`
- **method** `new ObjectArrayList()`
- **method** `public RepulsionTicker(ComponentType<EntityStore, Repulsion> repulsionComponentType, ComponentType<EntityStore, TransformComponent> transformComponentComponentType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spatialComponent)`
- **ctor** `scale(force)`
- **ctor** `subtract(position)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

