# server/core/modules/entity/player/PlayerSystems$UpdatePlayerRef.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSystems$UpdatePlayerRef.java`

## Types

### class `UpdatePlayerRef`

```java
public class UpdatePlayerRef extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `PlayerRef playerRefComponent`
- `Query<EntityStore> query`  
  _final_
- `Transform transform`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `getTransform()`
- **ctor** `getWorld()`
- **method** `void tick(float dt, int index, @NonNullDecl ArchetypeChunk<EntityStore> archetypeChunk, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `updatePosition(world, transform, headRotation)`

