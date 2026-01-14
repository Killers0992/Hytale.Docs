# server/core/modules/interaction/interaction/config/server/InterruptInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/InterruptInteraction.java`

## Types

### class `InterruptInteraction`

```java
public class InterruptInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<InterruptInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `InteractionTarget entityTarget`  
  _private_
- `String excludedTag`  
  _private_
- `int excludedTagIndex`  
  _private_
- `InteractionChain interactionChain`
- `InteractionManager interactionManagerComponent`
- `Set<InteractionType> interruptTypes`  
  _private_
- `ObjectIterator<InteractionChain> objectIterator`
- `Ref<EntityStore> ref`
- `String requiredTag`  
  _private_
- `int requiredTagIndex`  
  _private_
- `IntSet tags`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `cancelChains(interactionChain)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(context, ref)`
- **ctor** `getExpandedTagIndexes()`
- **ctor** `getOrCreateTagIndex(o.requiredTag)`
- **ctor** `getOrCreateTagIndex(o.excludedTag)`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **ctor** `next()`

