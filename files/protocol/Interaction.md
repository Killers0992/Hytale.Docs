# protocol/Interaction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/Interaction.java`

## Types

### class `Interaction`

```java
abstract class Interaction
```

#### Fields

- `InteractionCameraSettings camera`  
  _public_
- `boolean cancelOnItemChange`  
  _public_
- `InteractionEffects effects`  
  _public_
- `float horizontalSpeedMultiplier`  
  _public_
- `Interaction interaction`
- `int MAX_SIZE`  
  _final_
- `InteractionRules rules`  
  _public_
- `float runTime`  
  _public_
- `InteractionSettings> settings`
- `int startPos`
- `BreakBlockInteraction sub`
- `PickBlockInteraction sub`
- `UseBlockInteraction sub`
- `BlockConditionInteraction sub`
- `ChangeBlockInteraction sub`
- `ChangeStateInteraction sub`
- `RefillContainerInteraction sub`
- `SimpleBlockInteraction sub`
- `PlaceBlockInteraction sub`
- `UseEntityInteraction sub`
- `BuilderToolInteraction sub`
- `ModifyInventoryInteraction sub`
- `WieldingInteraction sub`
- `ConditionInteraction sub`
- `StatsConditionInteraction sub`
- `SelectInteraction sub`
- `RepeatInteraction sub`
- `EffectConditionInteraction sub`
- `ApplyForceInteraction sub`
- `ApplyEffectInteraction sub`
- `ClearEntityEffectInteraction sub`
- `ChangeStatInteraction sub`
- `MovementConditionInteraction sub`
- `ProjectileInteraction sub`
- `RemoveEntityInteraction sub`
- `ResetCooldownInteraction sub`
- `TriggerCooldownInteraction sub`
- `CooldownConditionInteraction sub`
- `ChainFlagInteraction sub`
- `IncrementCooldownInteraction sub`
- `CancelChainInteraction sub`
- `RunRootInteraction sub`
- `CameraInteraction sub`
- `SpawnDeployableFromRaycastInteraction sub`
- `ToggleGliderInteraction sub`
- `SimpleInteraction sub`
- `ChargingInteraction sub`
- `ChainingInteraction sub`
- `ReplaceInteraction sub`
- `FirstClickInteraction sub`
- `DamageEntityInteraction sub`
- `ParallelInteraction sub`
- `ChangeActiveSlotInteraction sub`
- `SerialInteraction sub`
- `MemoriesConditionInteraction sub`
- `int[] tags`  
  _public_
- `int typeId`
- `int typeId`
- `int typeIdLen`
- `int typeIdLen`
- `WaitForDataFrom waitForDataFrom`  
  _public_

#### Methods / Constructors

- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _abstract_
- **ctor** `computeSize()`
- **method** `int computeSizeWithTypeId()`  
  _public_
- **method** `Interaction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `error("Unknown polymorphic type ID " + typeId + " for Interaction")`
- **method** `int getTypeId()`  
  _public_
- **ctor** `if(interaction instanceof BreakBlockInteraction)`
- **ctor** `if(interaction instanceof PickBlockInteraction)`
- **ctor** `if(interaction instanceof UseBlockInteraction)`
- **ctor** `if(interaction instanceof BlockConditionInteraction)`
- **ctor** `if(interaction instanceof ChangeBlockInteraction)`
- **ctor** `if(interaction instanceof ChangeStateInteraction)`
- **ctor** `if(interaction instanceof RefillContainerInteraction)`
- **ctor** `if(interaction instanceof SimpleBlockInteraction)`
- **ctor** `if(interaction instanceof PlaceBlockInteraction)`
- **ctor** `if(interaction instanceof UseEntityInteraction)`
- **ctor** `if(interaction instanceof BuilderToolInteraction)`
- **ctor** `if(interaction instanceof ModifyInventoryInteraction)`
- **ctor** `if(interaction instanceof WieldingInteraction)`
- **ctor** `if(interaction instanceof ConditionInteraction)`
- **ctor** `if(interaction instanceof StatsConditionInteraction)`
- **ctor** `if(interaction instanceof SelectInteraction)`
- **ctor** `if(interaction instanceof RepeatInteraction)`
- **ctor** `if(interaction instanceof EffectConditionInteraction)`
- **ctor** `if(interaction instanceof ApplyForceInteraction)`
- **ctor** `if(interaction instanceof ApplyEffectInteraction)`
- **ctor** `if(interaction instanceof ClearEntityEffectInteraction)`
- **ctor** `if(interaction instanceof ChangeStatInteraction)`
- **ctor** `if(interaction instanceof MovementConditionInteraction)`
- **ctor** `if(interaction instanceof ProjectileInteraction)`
- **ctor** `if(interaction instanceof RemoveEntityInteraction)`
- **ctor** `if(interaction instanceof ResetCooldownInteraction)`
- **ctor** `if(interaction instanceof TriggerCooldownInteraction)`
- **ctor** `if(interaction instanceof CooldownConditionInteraction)`
- **ctor** `if(interaction instanceof ChainFlagInteraction)`
- **ctor** `if(interaction instanceof IncrementCooldownInteraction)`
- **ctor** `if(interaction instanceof CancelChainInteraction)`
- **ctor** `if(interaction instanceof RunRootInteraction)`
- **ctor** `if(interaction instanceof CameraInteraction)`
- **ctor** `if(interaction instanceof SpawnDeployableFromRaycastInteraction)`
- **ctor** `if(interaction instanceof ToggleGliderInteraction)`
- **ctor** `if(interaction instanceof SimpleInteraction)`
- **ctor** `if(interaction instanceof ChargingInteraction)`
- **ctor** `if(interaction instanceof ChainingInteraction)`
- **ctor** `if(interaction instanceof ReplaceInteraction)`
- **ctor** `if(interaction instanceof FirstClickInteraction)`
- **ctor** `if(interaction instanceof DamageEntityInteraction)`
- **ctor** `if(interaction instanceof ParallelInteraction)`
- **ctor** `if(interaction instanceof ChangeActiveSlotInteraction)`
- **ctor** `if(interaction instanceof SerialInteraction)`
- **ctor** `if(interaction instanceof MemoriesConditionInteraction)`
- **ctor** `length(buf, offset)`
- **ctor** `length(buffer, offset)`
- **ctor** `peek(buf, offset)`
- **ctor** `peek(buffer, offset)`
- **method** `int serialize(@Nonnull ByteBuf paramByteBuf)`  
  _abstract_
- **ctor** `serialize(buf)`
- **method** `int serializeWithTypeId(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `switch(typeId)`
- **ctor** `switch(typeId)`
- **ctor** `unknownPolymorphicType("Interaction", typeId)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writerIndex()`

