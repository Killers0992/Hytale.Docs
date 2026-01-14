# server/core/modules/interaction/interaction/config/server/OpenPageInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/OpenPageInteraction.java`

## Types

### class `OpenPageInteraction`

```java
public class OpenPageInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `boolean canCloseThroughInteraction`  
  _protected_
- `BuilderCodec<OpenPageInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Page page`  
  _protected_
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `PageUsageValidator> USAGE_VALIDATOR_MAP`
- `PageUsageValidator validator`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean canUse(Ref<EntityStore> param1Ref, Player param1Player, InteractionContext param1InteractionContext, ComponentAccessor<EntityStore> param1ComponentAccessor)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `get(this.page)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getStore()`
- **ctor** `put(page, validator)`
- **method** `void registerUsageValidator(Page page, PageUsageValidator validator)`  
  _static_
- **ctor** `setPage(ref, store, this.page, this.canCloseThroughInteraction)`

### interface `PageUsageValidator`

```java
static interface PageUsageValidator
```

#### Methods / Constructors

- **method** `boolean canUse(Ref<EntityStore> param1Ref, Player param1Player, InteractionContext param1InteractionContext, ComponentAccessor<EntityStore> param1ComponentAccessor)`

