# server/core/modules/interaction/interaction/config/client/FirstClickInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/FirstClickInteraction.java`

## Types

### class `FirstClickInteraction`

```java
public class FirstClickInteraction extends Interaction /* */
```

#### Fields

- `String click`  
  _protected_
- `InteractionSyncData clientState`
- `BuilderCodec<FirstClickInteraction> CODEC`  
  _final_
- `Label endLabel`
- `Interaction failedInteraction`
- `Label failedLabel`
- `return false`
- `String held`  
  _protected_
- `int HELD_LABEL_INDEX`  
  _final_
- `InteractionManager interactionManager`
- `Interaction nextInteraction`
- `com.hypixel.hytale.protocol.FirstClickInteraction p`
- `Ref<EntityStore> ref`
- `IInteractionSimulationHandler simulationHandler`
- `StringTag TAG_CLICK`  
  _final_
- `StringTag TAG_HELD`  
  _final_
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `FirstClickInteraction()`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getClientState()`
- **ctor** `getEntity()`
- **ctor** `getInteractionIdOrUnknown(this.click)`
- **ctor** `getInteractionIdOrUnknown(this.held)`
- **ctor** `getInteractionManager()`
- **ctor** `getInteractionOrUnknown(this.click)`
- **ctor** `getInteractionOrUnknown(this.held)`
- **ctor** `getInteractionSimulationHandler()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(this.click == null && this.held == null)`
- **ctor** `if(this.click != null)`
- **ctor** `if(this.held != null)`
- **ctor** `if(this.held != null)`
- **ctor** `jump(endLabel)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `of("Click")`
- **ctor** `of("Held")`
- **ctor** `resolveLabel(failedLabel)`
- **ctor** `resolveLabel(endLabel)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

