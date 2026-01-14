# server/core/modules/entitystats/EntityStatsSystems$Regenerate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$Regenerate.java`

## Types

### class `Regenerate`

```java
public class Regenerate extends LivingEntity> /* */ extends EntityTickingSystem<EntityStore> /* */ implements EntityStatsSystems.StatModifyingSystem /* */ implements EntityStatsSystems.StatModifyingSystem /* */
```

#### Fields

- `float amount`
- `ItemContainer armorContainer`
- `short armorContainerCapacity`
- `< armorContainerCapacity`
- `EntityStatMap> componentType`
- `EntityType> entityTypeComponent`
- `return false`
- `short i`
- `boolean invulnerable`
- `Item item`
- `ItemStack itemStack`
- `int j`
- `int k`
- `LivingEntity livingEntity`
- `EntityStatMap map`
- `Instant now`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `RegeneratingValue[] regenerating`
- `List<RegeneratingValue> regenValues`
- `int size`
- `< size`
- `< size`
- `< size`
- `int statIndex`
- `EntityStatValue value`
- `EntityStatValue value`
- `EntityStatValue value`

#### Methods / Constructors

- **ctor** `addStatValue(j, amount)`
- **ctor** `for(int statIndex = 1; statIndex < size; statIndex++)`
- **ctor** `for(RegeneratingValue regeneratingValue : regenerating)`
- **ctor** `for(int k = 1; k < size; k++)`
- **ctor** `for(RegeneratingValue regeneratingValue : regenValues)`
- **ctor** `for(int j = 1; j < size; j++)`
- **ctor** `get(statIndex)`
- **ctor** `get(k)`
- **ctor** `get(k)`
- **ctor** `get(j)`
- **ctor** `getArmor()`
- **ctor** `getCapacity()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.entityTypeComponent)`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `getNow()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getRegeneratingValues()`
- **ctor** `if(map.tempRegenerationValues.length < size)`
- **ctor** `if(value != null)`
- **ctor** `if(value != null)`
- **ctor** `if(value != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public Regenerate(ComponentType<EntityStore, EntityStatMap> componentType, ComponentType<EntityStore, EntityType> entityTypeComponent)`
- **ctor** `size()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

