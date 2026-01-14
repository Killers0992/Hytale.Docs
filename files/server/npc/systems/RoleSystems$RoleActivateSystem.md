# server/npc/systems/RoleSystems$RoleActivateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/RoleSystems$RoleActivateSystem.java`

## Types

### class `RoleActivateSystem`

```java
public class RoleActivateSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `Query<EntityStore> query`  
  _final_
- `Role role`
- `Role role`

#### Methods / Constructors

- **ctor** `activate()`
- **ctor** `activate()`
- **ctor** `activate()`
- **ctor** `clearOnce()`
- **ctor** `deactivate()`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponent(this.modelComponentType)`
- **ctor** `getComponent(this.boundingBoxComponentType)`
- **ctor** `getComponent(this.npcComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRole()`
- **ctor** `getRole()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `resetAllBlockSensors()`
- **method** `public RoleActivateSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType)`

