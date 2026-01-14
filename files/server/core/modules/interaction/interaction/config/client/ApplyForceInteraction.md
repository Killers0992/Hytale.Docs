# server/core/modules/interaction/interaction/config/client/ApplyForceInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ApplyForceInteraction.java`

## Types

### class `ApplyForceInteraction`

```java
public class ApplyForceInteraction extends SimpleInteraction /* */
```

#### Fields

- `boolean adjustVertical`  
  _private_
- `ApplyForceState applyForceState`
- `ChangeVelocityType changeVelocityType`  
  _private_
- `boolean checkCollision`
- `boolean checkGround`
- `InteractionSyncData clientState`
- `BuilderCodec<ApplyForceInteraction> CODEC`  
  _final_
- `BuilderCodec<Force> CODEC`  
  _final_
- `boolean collided`
- `int COLLISION_LABEL_INDEX`  
  _final_
- `float collisionCheckDelay`  
  _private_
- `String collisionInteraction`  
  _private_
- `CommandBuffer<EntityStore> commandBuffer`
- `InteractionSyncData contextState`
- `InteractionSyncData contextState`
- `Vector3d direction`  
  _private_
- `float duration`  
  _private_
- `Label endLabel`
- `ObjectList<Ref<EntityStore>> entities`
- `Vector3f entityHeadRotation`
- `MovementStates entityMovementStates`
- `Ref<EntityStore> entityRef`
- `Store<EntityStore> entityStore`
- `double force`  
  _private_
- `Vector3d forceDirection`
- `Force[] forces`  
  _private_
- `int GROUND_LABEL_INDEX`  
  _final_
- `float groundCheckDelay`  
  _private_
- `String groundInteraction`  
  _private_
- `HeadRotation headRotationComponent`
- `int i`
- `boolean instantlyComplete`
- `Interaction interaction`
- `int LABEL_COUNT`  
  _final_
- `Label[] labels`
- `float lookX`
- `MovementStatesComponent movementStatesComponent`
- `EntityStore> networkSendableSpatialComponent`
- `int NEXT_LABEL_INDEX`  
  _final_
- `boolean onGround`
- `com.hypixel.hytale.protocol.ApplyForceInteraction p`
- `float raycastDistance`  
  _private_
- `float raycastHeightOffset`  
  _private_
- `RaycastMode raycastMode`  
  _private_
- `float SPATIAL_STRUCTURE_RADIUS`  
  _final_
- `SpatialStructure<Ref<EntityStore>> spatialStructure`
- `boolean timerFinished`
- `TransformComponent transformComponent`
- `return true`
- `Velocity velocityComponent`
- `VelocityConfig velocityConfig`  
  _private_
- `ChangeVelocityType velocityType`
- `FloatRange verticalClamp`  
  _private_
- `boolean waitForCollision`  
  _private_
- `boolean waitForGround`  
  _private_

#### Methods / Constructors

- **ctor** `addInstruction(forceDirection, null, ChangeVelocityType.Add)`
- **ctor** `addInstruction(forceDirection, null, ChangeVelocityType.Set)`
- **ctor** `ApplyForceInteraction()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `clone()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `for(Force force : this.forces)`
- **ctor** `for(int i = 0; i < labels.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getInteractionOrUnknown(id)`
- **ctor** `getMovementStates()`
- **ctor** `getRotation()`
- **ctor** `getSpatialStructure()`
- **ctor** `getState()`
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(firstRun)`
- **ctor** `if(force.adjustVertical)`
- **ctor** `if(this.verticalClamp != null)`
- **ctor** `if(onGround)`
- **method** `else if(collided)`
- **method** `else if(timerFinished)`
- **ctor** `if(id != null)`
- **ctor** `if(this.verticalClamp != null)`
- **ctor** `jump(endLabel)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `resolve(builder, this.next, labels[0], endLabel)`
- **method** `void resolve(@Nonnull OperationsBuilder builder, @Nullable String id, @Nonnull Label label, @Nonnull Label endLabel)`  
  _static_
- **ctor** `resolveLabel(endLabel)`
- **ctor** `resolveLabel(label)`
- **ctor** `rotateX(lookX)`
- **ctor** `rotateY(entityHeadRotation.y)`
- **ctor** `scale(force.force)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `simulateTick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `switch(applyForceState)`
- **ctor** `switch(velocityType)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `toArray(x$0 -> new AppliedForce[x$0])`
- **ctor** `toPacket()`
- **method** `AppliedForce toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `Force`

```java
static class Force implements NetworkSerializable<AppliedForce> /* */
```

#### Fields

- `boolean adjustVertical`  
  _private_
- `BuilderCodec<Force> CODEC`  
  _final_
- `Vector3d direction`  
  _private_
- `double force`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `AppliedForce toPacket()`  
  _public_

