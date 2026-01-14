# server/npc/corecomponents/combat/ActionApplyEntityEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/combat/ActionApplyEntityEffect.java`

## Types

### class `ActionApplyEntityEffect`

```java
public class ActionApplyEntityEffect extends ActionBase /* */
```

#### Fields

- `EffectControllerComponent effectControllerComponent`
- `EntityEffect entityEffect`
- `int entityEffectId`  
  _final_
- `Ref<EntityStore> targetRef`
- `return true`
- `return true`
- `boolean useTarget`  
  _final_

#### Methods / Constructors

- **method** `public ActionApplyEntityEffect(@Nonnull BuilderActionApplyEntityEffect builder, @Nonnull BuilderSupport support)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nullable InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAsset(this.entityEffectId)`
- **ctor** `getEntityEffect(support)`
- **ctor** `if(entityEffect != null)`
- **ctor** `if(effectControllerComponent != null)`
- **ctor** `isUseTarget(support)`

