# builtin/mounts/MountSystems$RemoveMountedBy.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/MountSystems$RemoveMountedBy.java`

## Types

### class `RemoveMountedBy`

```java
public class RemoveMountedBy extends RefSystem<EntityStore> /* */
```

#### Fields

- `MountedByComponent by`
- `MountedComponent mounted`
- `Ref<EntityStore> target`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **ctor** `getMountedToEntity()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

