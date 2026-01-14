# server/core/modules/interaction/interaction/config/selector/ClientSourcedSelector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/selector/ClientSourcedSelector.java`

## Types

### class `ClientSourcedSelector`

```java
public class ClientSourcedSelector implements Selector /* */
```

#### Fields

- `InteractionContext context`  
  _final_
- `SelectedHitEntity[] hits`
- `Selector parent`  
  _final_
- `EntityStore store`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **method** `public ClientSourcedSelector(Selector parent, InteractionContext context)`
- **ctor** `for(SelectedHitEntity info : hits)`
- **ctor** `getExternalData()`
- **ctor** `getRefFromNetworkId(info.networkId)`
- **ctor** `if(targetRef != null)`
- **method** `void selectTargetBlocks(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull TriIntConsumer consumer)`  
  _public_
- **ctor** `selectTargetBlocks(commandBuffer, ref, consumer)`
- **method** `void selectTargetEntities(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull BiConsumer<Ref<EntityStore>, Vector4d> consumer, Predicate<Ref<EntityStore>> filter)`  
  _public_
- **method** `void tick(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, float time, float runTime)`  
  _public_
- **ctor** `tick(commandBuffer, ref, time, runTime)`

