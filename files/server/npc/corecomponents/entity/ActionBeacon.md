# server/npc/corecomponents/entity/ActionBeacon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/ActionBeacon.java`

## Types

### class `ActionBeacon`

```java
public class ActionBeacon extends ActionBase /* */
```

#### Fields

- `double angleX`
- `double angleY`
- `BeaconSupport beaconSupportComponent`
- `Vector3f color`
- `double expirationTime`  
  _final_
- `return false`
- `int i`
- `Matrix4d matrix`
- `String message`  
  _final_
- `Model model`
- `ModelComponent modelComponent`
- `NPCEntity npcComponent`
- `Vector3d pos`
- `PositionCache positionCache`
- `ThreadLocalRandom random`
- `double range`  
  _final_
- `Role role`
- `int sendCount`  
  _final_
- `List<Ref<EntityStore>> sendList`  
  _final_
- `Ref<EntityStore> target`
- `float targetEyeHeight`
- `int[] targetGroups`  
  _final_
- `ModelComponent targetModelComponent`
- `Vector3d targetPos`
- `int targetToSendSlot`  
  _final_
- `TransformComponent targetTransformComponent`
- `Matrix4d tmp`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **method** `public ActionBeacon(@Nonnull BuilderActionBeacon builderActionBeacon, @Nonnull BuilderSupport support)`
- **ctor** `atan2(-z, -x)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `clear()`
- **ctor** `current()`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **method** `boolean filterNPCs(@Nonnull Ref<EntityStore> ref, @Nonnull ActionBeacon _this, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `for(int i = 0; i < this.sendList.size()`
- **ctor** `getExpirationTime()`
- **ctor** `getMessage(support)`
- **ctor** `getModel()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPositionCache()`
- **ctor** `getRange()`
- **ctor** `getRole()`
- **ctor** `getSendCount()`
- **ctor** `getTargetGroups(support)`
- **ctor** `getTargetToSendSlot(support)`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `identity()`
- **ctor** `if(this.sendCount <= 0)`
- **method** `new Matrix4d()`
- **method** `new Matrix4d()`
- **ctor** `postMessage(this.message, target, this.expirationTime)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireEntityDistanceUnsorted(this.range)`
- **ctor** `rotateAxis(angleY + 1.5707963705062866D, 0.0D, 1.0D, 0.0D, tmp)`
- **ctor** `rotateAxis(angleX, 1.0D, 0.0D, 0.0D, tmp)`
- **method** `void sendNPCMessage(@Nonnull Ref<EntityStore> self, @Nonnull Ref<EntityStore> targetRef, @Nonnull Ref<EntityStore> target, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_

