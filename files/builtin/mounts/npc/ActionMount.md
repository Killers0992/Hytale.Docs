# builtin/mounts/npc/ActionMount.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/mounts/npc/ActionMount.java`

## Types

### class `ActionMount`

```java
public class ActionMount extends ActionBase
```

#### Fields

- `float anchorX`  
  _final_
- `float anchorY`  
  _final_
- `float anchorZ`  
  _final_
- `String EMPTY_ROLE_ID`  
  _final_
- `int emptyRoleIndex`  
  _final_
- `return false`
- `return false`
- `NPCMountComponent mountComponent`
- `NPCMountComponent> mountComponentType`
- `MovementConfig movementConfig`
- `String movementConfigId`  
  _final_
- `MovementManager movementManagerComponent`
- `Player playerComponent`
- `PhysicsValues playerPhysicsValues`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> playerReference`
- `Ref<EntityStore> target`
- `boolean targetExists`
- `return true`

#### Methods / Constructors

- **method** `public ActionMount(@Nonnull BuilderActionMount builderActionMount, @Nonnull BuilderSupport builderSupport)`
- **ctor** `applyDefaultSettings()`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `ensureAndGetComponent(ref, mountComponentType)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAnchorX(builderSupport)`
- **ctor** `getAnchorY(builderSupport)`
- **ctor** `getAnchorZ(builderSupport)`
- **ctor** `getAsset(this.movementConfigId)`
- **ctor** `getComponent(ref, mountComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getIndex("Empty_Role")`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getInteractionIterationTarget()`
- **ctor** `getMovementConfig(builderSupport)`
- **ctor** `if(mountComponent != null)`
- **ctor** `if(movementConfig != null)`
- **ctor** `setAnchor(this.anchorX, this.anchorY, this.anchorZ)`
- **ctor** `setOwnerPlayerRef(playerRefComponent)`

