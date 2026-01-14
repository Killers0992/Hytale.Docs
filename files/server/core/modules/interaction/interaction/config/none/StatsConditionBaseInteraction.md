# server/core/modules/interaction/interaction/config/none/StatsConditionBaseInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/StatsConditionBaseInteraction.java`

## Types

### class `StatsConditionBaseInteraction`

```java
abstract class StatsConditionBaseInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<StatsConditionBaseInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Int2FloatMap costs`  
  _protected_
- `boolean lenient`  
  _protected_
- `boolean lessThan`  
  _protected_
- `Object2FloatMap<String> rawCosts`  
  _protected_
- `Ref<EntityStore> ref`
- `ValueType valueType`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canAfford(@Nonnull Ref<EntityStore> paramRef, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`  
  _abstract_
- **method** `boolean canOverdraw(float value, float min)`  
  _protected_
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `return(this.lenient && value > 0.0F && min < 0.0F)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

