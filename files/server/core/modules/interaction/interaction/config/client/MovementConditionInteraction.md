# server/core/modules/interaction/interaction/config/client/MovementConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/MovementConditionInteraction.java`

## Types

### class `MovementConditionInteraction`

```java
public class MovementConditionInteraction extends SimpleInteraction /* */
```

#### Fields

- `String back`  
  _private_
- `int BACK_LABEL_INDEX`  
  _final_
- `int BACK_LEFT_LABEL_INDEX`  
  _final_
- `int BACK_RIGHT_LABEL_INDEX`  
  _final_
- `String backLeft`  
  _private_
- `String backRight`  
  _private_
- `BuilderCodec<MovementConditionInteraction> CODEC`  
  _final_
- `Label endLabel`
- `int FAILED_LABEL_INDEX`  
  _final_
- `String forward`  
  _private_
- `int FORWARD_LABEL_INDEX`  
  _final_
- `int FORWARD_LEFT_LABEL_INDEX`  
  _final_
- `int FORWARD_RIGHT_LABEL_INDEX`  
  _final_
- `String forwardLeft`  
  _private_
- `String forwardRight`  
  _private_
- `int i`
- `Interaction interaction`
- `Label[] labels`
- `String left`  
  _private_
- `int LEFT_LABEL_INDEX`  
  _final_
- `com.hypixel.hytale.protocol.MovementConditionInteraction p`
- `String right`  
  _private_
- `int RIGHT_LABEL_INDEX`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `for(int i = 0; i < labels.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getInteractionIdOrUnknown(this.forward)`
- **ctor** `getInteractionIdOrUnknown(this.back)`
- **ctor** `getInteractionIdOrUnknown(this.left)`
- **ctor** `getInteractionIdOrUnknown(this.right)`
- **ctor** `getInteractionIdOrUnknown(this.forwardLeft)`
- **ctor** `getInteractionIdOrUnknown(this.forwardRight)`
- **ctor** `getInteractionIdOrUnknown(this.backLeft)`
- **ctor** `getInteractionIdOrUnknown(this.backRight)`
- **ctor** `getInteractionOrUnknown(id)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(id != null)`
- **ctor** `jump(endLabel)`
- **method** `new MatchException(null, null)`
- **ctor** `MovementConditionInteraction()`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `resolve(builder, this.failed, labels[0], endLabel)`
- **ctor** `resolve(builder, this.forward, labels[1], endLabel)`
- **ctor** `resolve(builder, this.back, labels[2], endLabel)`
- **ctor** `resolve(builder, this.left, labels[3], endLabel)`
- **ctor** `resolve(builder, this.right, labels[4], endLabel)`
- **ctor** `resolve(builder, this.forwardLeft, labels[5], endLabel)`
- **ctor** `resolve(builder, this.forwardRight, labels[6], endLabel)`
- **ctor** `resolve(builder, this.backLeft, labels[7], endLabel)`
- **ctor** `resolve(builder, this.backRight, labels[8], endLabel)`
- **method** `void resolve(@Nonnull OperationsBuilder builder, @Nullable String id, @Nonnull Label label, @Nonnull Label endLabel)`  
  _static_
- **ctor** `resolveLabel(endLabel)`
- **ctor** `resolveLabel(label)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_

