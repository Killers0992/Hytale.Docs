# server/flock/corecomponents/ActionFlockBeacon.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/corecomponents/ActionFlockBeacon.java`

## Types

### class `ActionFlockBeacon`

```java
public class ActionFlockBeacon extends ActionBase /* */
```

#### Fields

- `BeaconSupport> BEACON_SUPPORT_COMPONENT_TYPE`
- `BeaconSupport beaconSupport`
- `EntityGroup> ENTITY_GROUP_COMPONENT_TYPE`
- `EntityGroup entityGroup`
- `double expirationTime`  
  _final_
- `return false`
- `FlockMembership> FLOCK_MEMBERSHIP_COMPONENT_TYPE`
- `FlockMembership flockMembership`
- `Ref<EntityStore> flockReference`
- `Ref<EntityStore> leaderReference`
- `String message`  
  _final_
- `int sendTargetSlot`  
  _final_
- `boolean sendToLeaderOnly`  
  _final_
- `boolean sendToSelf`  
  _final_
- `Ref<EntityStore> targetRef`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public ActionFlockBeacon(@Nonnull BuilderActionFlockBeacon builderActionFlockBeacon, @Nonnull BuilderSupport builderSupport)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getComponent(ref, FLOCK_MEMBERSHIP_COMPONENT_TYPE)`
- **ctor** `getComponent(flockReference, ENTITY_GROUP_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BEACON_SUPPORT_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getExpirationTime()`
- **ctor** `getLeaderRef()`
- **ctor** `getMessage(builderSupport)`
- **ctor** `getSendTargetSlot(builderSupport)`
- **ctor** `if(this.sendToLeaderOnly)`
- **ctor** `isSendToLeaderOnly()`
- **ctor** `isSendToSelf()`
- **ctor** `postMessage(this.message, targetRef, this.expirationTime)`
- **method** `void sendNPCMessage(@Nonnull Ref<EntityStore> ref, @Nullable Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _protected_

