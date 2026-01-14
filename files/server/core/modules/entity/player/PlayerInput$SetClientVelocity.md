# server/core/modules/entity/player/PlayerInput$SetClientVelocity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerInput$SetClientVelocity.java`

## Types

### class `SetClientVelocity`

```java
public class SetClientVelocity implements PlayerInput.InputUpdate /* */
```

#### Fields

- `Vector3d velocity`  
  _final_
- `Velocity velocityComponent`

#### Methods / Constructors

- **method** `void apply(CommandBuffer<EntityStore> commandBuffer, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, int index)`  
  _public_
- **method** `Vector3d getVelocity()`  
  _public_
- **ctor** `setClient(this.velocity)`
- **method** `public SetClientVelocity(Vector3d velocity)`
- **method** `new Vector3d(velocity.x, velocity.y, velocity.z)`

