# server/core/modules/entitystats/EntityStatsSystems$Changes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$Changes.java`

## Types

### class `Changes`

```java
public class Changes extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `InteractionChain chain`
- `EntityStatMap> componentType`
- `InteractionContext context`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityStatMap entityStatMapComponent`
- `EntityStatType entityStatType`
- `EntityStatValue entityStatValue`
- `return false`
- `return false`
- `return false`
- `int i`
- `InteractionManager interactionManagerComponent`
- `String interactions`
- `boolean isDead`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `FloatList statChangeList`
- `Int2ObjectMap<List<EntityStatUpdate>> statChanges`
- `int statIndex`
- `float statPrevious`
- `float statValue`
- `Int2ObjectMap<FloatList> statValues`
- `EntityStatUpdate update`
- `List<EntityStatUpdate> updates`

#### Methods / Constructors

- **method** `public Changes(ComponentType<EntityStore, EntityStatMap> componentType)`
- **ctor** `for(int statIndex = 0; statIndex < entityStatMapComponent.size()`
- **ctor** `for(int i = 0; i < updates.size()`
- **ctor** `forInteraction(interactionManager, ref, InteractionType.EntityStatEffect, componentAccessor)`
- **ctor** `get(statIndex)`
- **ctor** `get(statIndex)`
- **ctor** `get(statIndex)`
- **ctor** `get(i)`
- **ctor** `getAsset(statIndex)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getFloat(i * 2)`
- **ctor** `getFloat(i * 2 + 1)`
- **ctor** `getInteractions()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSelfStatValues()`
- **ctor** `getSelfUpdates()`
- **ctor** `if(entityStatValue != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `queueExecuteChain(chain)`
- **ctor** `return(previousValue < 0.0F && value >= 0.0F)`
- **ctor** `return(previousValue > 0.0F && value < 0.0F)`
- **method** `void runInteractions(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionManager interactionManager, @Nullable EntityStatType.EntityStatEffects valueEffects, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean testMaxValue(float value, float previousValue, @Nonnull EntityStatValue stat, @Nullable EntityStatType.EntityStatEffects valueEffects)`  
  _static_
- **method** `boolean testMinValue(float value, float previousValue, @Nonnull EntityStatValue stat, @Nullable EntityStatType.EntityStatEffects valueEffects)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

