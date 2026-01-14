# server/core/modules/interaction/interaction/config/client/ChargingInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ChargingInteraction.java`

## Types

### class `ChargingInteraction`

```java
public class ChargingInteraction extends Interaction /* */
```

#### Fields

- `BuilderCodec<ChargingInteraction> ABSTRACT_CODEC`  
  _final_
- `boolean allowIndefiniteHold`  
  _protected_
- `boolean cancelOnOtherClick`  
  _protected_
- `Float2IntOpenHashMap chargedNext`
- `float chargeValue`
- `float chargeValue`
- `float CHARGING_CANCELED`  
  _final_
- `float CHARGING_HELD`  
  _final_
- `ChargingDelay chargingDelay`  
  _protected_
- `InteractionSyncData clientData`
- `float closestDiff`
- `int closestValue`
- `BuilderCodec<ChargingInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `DamageDataComponent damageDataComponent`
- `BuilderCodec<ChargingDelay> DELAY_CODEC`  
  _final_
- `float diff`
- `boolean displayProgress`  
  _protected_
- `Float2ObjectMap.Entry<String> e`
- `Label end`
- `Float2ObjectMap.Entry<String> entry`
- `String failed`  
  _protected_
- `int failedIndex`
- `boolean failOnDamage`  
  _protected_
- `return false`
- `return false`
- `MetaKey<Object2IntMap<InteractionType>> FORK_COUNTS`  
  _final_
- `InteractionContext forkContext`
- `InteractionChain forked`
- `MetaKey<InteractionChain> FORKED_CHAIN`  
  _final_
- `String forkInteraction`
- `String> forks`
- `float highestChargeValue`  
  _protected_
- `int i`
- `int i`
- `int index`
- `Interaction interaction`
- `Interaction interaction`
- `Object2IntOpenHashMap<InteractionType> intForks`
- `FloatIterator iterator`
- `float key`
- `Label[] labels`
- `boolean matches`
- `float max`
- `float mouseSensitivityAdjustmentDuration`  
  _protected_
- `float mouseSensitivityAdjustmentTarget`  
  _protected_
- `Float2ObjectMap<String> next`  
  _protected_
- `float nextFloat`
- `ObjectIterator<Float2ObjectMap.Entry<String>> objectIterator`
- `ObjectIterator<Float2ObjectMap.Entry<String>> objectIterator`
- `com.hypixel.hytale.protocol.ChargingInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `float seconds`  
  _final_
- `int serverCount`
- `Object2IntMap<InteractionType> serverForkCounts`
- `IInteractionSimulationHandler simulationHandler`
- `float[] sortedKeys`  
  _protected_
- `StringTag TAG_FAILED`  
  _final_
- `ChargingTag that`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `afterDecode(interaction -> { float max = 0.0F; if (interaction.next != null)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `ChargingInteraction()`
- **method** `private ChargingTag(float seconds)`
- **method** `new ChargingTag(seconds)`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `duplicate()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `new Float2IntOpenHashMap()`
- **ctor** `for(float e : this.sortedKeys)`
- **ctor** `for(i = 0; i < labels.length; i++)`
- **ctor** `for(i = 0; i < this.sortedKeys.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getChargeValue(firstRun, time, type, context, ref, cooldownHandler)`
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity()`
- **ctor** `getInteractionIdOrUnknown(this.failed)`
- **ctor** `getInteractionOrUnknown(this.failed)`
- **ctor** `getInteractionSimulationHandler()`
- **ctor** `getMetaObject(FORK_COUNTS)`
- **ctor** `getMetaObject(FORKED_CHAIN)`
- **method** `double getSeconds()`  
  _public_
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(clientData.forkCounts != null && this.forks != null)`
- **ctor** `if(i == 0)`
- **ctor** `if(clientData.chargeValue == -1.0F)`
- **ctor** `if(clientData.chargeValue == -2.0F)`
- **ctor** `if(chargeValue < e)`
- **ctor** `if(closestValue == -1 || diff < closestDiff)`
- **ctor** `if(this.sortedKeys != null)`
- **ctor** `if(this.failed != null)`
- **ctor** `if(this.next != null)`
- **ctor** `if(this.next != null)`
- **ctor** `if(this.forks != null)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `jump(end)`
- **ctor** `jump(end)`
- **ctor** `jumpToChargeValue(context, chargeValue)`
- **ctor** `jumpToChargeValue(context, chargeValue)`
- **method** `void jumpToChargeValue(@Nonnull InteractionContext context, float chargeValue)`  
  _private_
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `nextFloat()`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `of("Failed")`
- **method** `ChargingTag of(float seconds)`  
  _static_
- **ctor** `putMetaObject(FORKED_CHAIN, forked)`
- **ctor** `registerMetaObject(i -> null)`
- **ctor** `resolveLabel(labels[i])`
- **ctor** `resolveLabel(labels[failedIndex])`
- **ctor** `resolveLabel(end)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `sort(interaction.sortedKeys)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `toFloatArray()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

### class `ChargingTag`

```java
static class ChargingTag implements CollectorTag
```

#### Fields

- `return false`
- `float seconds`  
  _final_
- `ChargingTag that`
- `return true`

#### Methods / Constructors

- **method** `private ChargingTag(float seconds)`
- **method** `new ChargingTag(seconds)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `double getSeconds()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `ChargingTag of(float seconds)`  
  _static_
- **method** `String toString()`  
  _public_

