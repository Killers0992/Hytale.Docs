# builtin/npccombatactionevaluator/corecomponents/CombatTargetCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/npccombatactionevaluator/corecomponents/CombatTargetCollector.java`

## Types

### class `CombatTargetCollector`

```java
public class CombatTargetCollector implements ISensorEntityCollector
```

#### Fields

- `Attitude attitude`
- `double closestHostileDistanceSquared`  
  _private_
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `double distanceSquared`
- `Role role`  
  _private_
- `Vector3d selfPos`
- `TargetMemory targetMemory`  
  _private_
- `Vector3d targetPos`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(targetRef)`
- **ctor** `add(targetRef)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **method** `void cleanup()`  
  _public_
- **method** `void collectMatching(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void collectNonMatching(@Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `distanceSquaredTo(targetPos)`
- **ctor** `getAttitude(ref, targetRef, componentAccessor)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getKnownFriendlies()`
- **ctor** `getKnownHostiles()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `if(distanceSquared < this.closestHostileDistanceSquared)`
- **method** `void init(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `log("%s: Registered new hostile %s", ref, targetRef)`
- **ctor** `log("%s: Registered new friendly %s", ref, targetRef)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireAttitudeCache()`
- **ctor** `return(this.targetMemory == null)`
- **ctor** `setClosestHostile(targetRef)`
- **ctor** `switch(attitude)`
- **method** `boolean terminateOnFirstMatch()`  
  _public_

