# server/core/modules/physics/systems/VelocitySystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/physics/systems/VelocitySystems.java`

## Types

### class `VelocitySystems`

```java
public class VelocitySystems
```

#### Fields

- `Query<EntityStore> query`  
  _final_
- `Velocity> velocityComponentType`

#### Methods / Constructors

- **method** `public AddSystem(ComponentType<EntityStore, Velocity> velocityComponentType)`
- **ctor** `ensureComponent(this.velocityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `AddSystem`

```java
static class AddSystem extends HolderSystem<EntityStore>
```

#### Fields

- `Query<EntityStore> query`  
  _final_
- `Velocity> velocityComponentType`

#### Methods / Constructors

- **method** `public AddSystem(ComponentType<EntityStore, Velocity> velocityComponentType)`
- **ctor** `ensureComponent(this.velocityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

