# builtin/deployables/component/DeployableOwnerComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/deployables/component/DeployableOwnerComponent.java`

## Types

### class `DeployableOwnerComponent`

```java
public class DeployableOwnerComponent implements Component<EntityStore>
```

#### Fields

- `int current`
- `int current`
- `DeployableComponent deployableComponent`
- `DeployableComponent deployableComponent`
- `DeployableConfig deployableConfig`
- `DeployableConfig deployableConfig`
- `Object2IntMap<String> deployableCountPerId`  
  _final_
- `Ref<EntityStore> deployableRef`
- `Ref<EntityStore>>> deployables`
- `List<Ref<EntityStore>> deployablesForDestruction`  
  _final_
- `int diff`
- `int diff`
- `GameplayConfig gameplayConfig`
- `int limit`
- `int limit`
- `Ref<EntityStore>>> tempDestructionList`
- `World world`

#### Methods / Constructors

- **ctor** `add(deployablePair)`
- **ctor** `add(deployableRef)`
- **ctor** `add(deployablePair)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `decrementId(id)`
- **method** `void decrementId(@Nonnull String id)`  
  _private_
- **method** `void deRegisterDeployable(@Nonnull String id, @Nonnull Ref<EntityStore> deployable)`  
  _public_
- **ctor** `for(Pair<String, Ref<EntityStore>> deployablePair : this.deployables)`
- **ctor** `for(Pair<String, Ref<EntityStore>> deployablePair : this.deployables)`
- **ctor** `for(Pair<String, Ref<EntityStore>> deployablePair : this.deployables)`
- **ctor** `for(Ref<EntityStore> deployableEntityRef : this.deployablesForDestruction)`
- **method** `DeployableOwnerComponent> getComponentType()`
- **ctor** `getConfig()`
- **ctor** `getConfig()`
- **method** `int getCurrentDeployablesById(@Nonnull String id)`  
  _private_
- **ctor** `getCurrentDeployablesById(id)`
- **ctor** `getDeployableOwnerComponentType()`
- **ctor** `getGameplayConfig()`
- **ctor** `getMaxDeployableEntities()`
- **method** `int getMaxDeployablesForId(@Nonnull DeployableComponent comp)`  
  _static_
- **ctor** `getMaxDeployablesForId(deployableComponent)`
- **method** `int getMaxDeployablesGlobal(@Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `getMaxLiveCount()`
- **ctor** `getOrDefault(id, 0)`
- **ctor** `getWorld()`
- **ctor** `handleGlobalDeployableLimit(store, owner)`
- **method** `void handleGlobalDeployableLimit(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> owner)`  
  _private_
- **ctor** `handleOverMaxDeployableDestruction(commandBuffer)`
- **method** `void handleOverMaxDeployableDestruction(@Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `handlePerDeployableLimit(id, deployableComp)`
- **method** `void handlePerDeployableLimit(@Nonnull String id, @Nonnull DeployableComponent deployableComponent)`  
  _private_
- **ctor** `incrementId(id)`
- **method** `void incrementId(@Nonnull String id)`  
  _private_
- **method** `new KnockbackComponent()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **ctor** `put(id, 1)`
- **ctor** `put(id, 0)`
- **method** `void registerDeployable(@Nonnull Ref<EntityStore> owner, @Nonnull DeployableComponent deployableComp, @Nonnull String id, @Nonnull Ref<EntityStore> deployable, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `removeAll(this.tempDestructionList)`
- **ctor** `removeAll(this.tempDestructionList)`
- **method** `void tick(@Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `value()`

