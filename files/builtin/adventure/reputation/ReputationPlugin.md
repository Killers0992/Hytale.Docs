# builtin/adventure/reputation/ReputationPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/reputation/ReputationPlugin.java`

## Types

### class `ReputationPlugin`

```java
public class ReputationPlugin extends JavaPlugin
```

#### Fields

- `int i`
- `int i`
- `return instance`
- `ReputationPlugin instance`  
  _static_
- `int maxReputationValue`  
  _private_
- `int minReputationValue`  
  _private_
- `int newReputationValue`
- `return newReputationValue`
- `int newValue`
- `int NO_REPUTATION_GROUP`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `Player playerComponent`
- `PlayerConfigData playerConfigData`
- `int previousMaxValue`
- `Object2IntOpenHashMap<String> reputationData`
- `Object2IntMap<String> reputationData`
- `Object2IntMap<String> reputationData`
- `ReputationDataResource reputationDataResource`
- `ReputationDataResource> reputationDataResourceType`
- `ReputationGameplayConfig reputationGameplayConfig`
- `ReputationGameplayConfig reputationGameplayConfig`
- `ReputationGameplayConfig reputationGameplayConfig`
- `ReputationGameplayConfig reputationGameplayConfig`
- `ReputationGameplayConfig reputationGameplayConfig`
- `ReputationGroup reputationGroup`
- `ReputationGroup reputationGroup`
- `ReputationGroup reputationGroup`
- `ReputationGroup reputationGroup`
- `ReputationGroupComponent reputationGroupComponent`
- `ReputationGroupComponent reputationGroupComponent`
- `ReputationGroupComponent reputationGroupComponent`
- `ReputationGroupComponent> reputationGroupComponentType`
- `String reputationGroupId`
- `String reputationGroupId`
- `ReputationRank reputationRank`
- `ReputationRank reputationRank`
- `ReputationRank reputationRank`
- `List<ReputationRank> reputationRanks`  
  _private_
- `int value`
- `int value`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **method** `int changeReputation(@Nonnull Player player, @Nonnull Ref<EntityStore> npcRef, int value, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `int changeReputation(@Nonnull Player player, @Nonnull String reputationGroupId, int value, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return changeReputation(world, reputationGroupId, value)`
- **method** `int changeReputation(@Nonnull World world, @Nonnull String reputationGroupId, int value)`  
  _public_
- **method** `int computeReputation(@Nonnull Object2IntMap<String> reputationData, @Nonnull ReputationGroup reputationGroup, int value)`  
  _private_
- **ctor** `for(int i = 1; i < this.reputationRanks.size()`
- **ctor** `for(int i = 0; i < this.reputationRanks.size()`
- **method** `ReputationPlugin get()`  
  _static_
- **ctor** `get(i)`
- **ctor** `get(i)`
- **ctor** `getAsset(reputationGroupId)`
- **ctor** `getAsset(reputationGroupId)`
- **ctor** `getAsset(reputationGroupId)`
- **ctor** `getAsset(reputationGroupId)`
- **method** `Attitude getAttitude(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> npc)`  
  _public_
- **method** `Attitude getAttitude(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> npcRef)`  
  _public_
- **ctor** `getComponent(npcRef, this.reputationGroupComponentType)`
- **ctor** `getComponent(npcEntityRef, this.reputationGroupComponentType)`
- **ctor** `getComponent(npcRef, this.reputationGroupComponentType)`
- **ctor** `getMaxValue()`
- **ctor** `getMaxValue()`
- **ctor** `getMaxValue()`
- **ctor** `getMinValue()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getReputationData()`
- **method** `ReputationGroupComponent> getReputationGroupComponentType()`
- **ctor** `getReputationGroupId()`
- **ctor** `getReputationGroupId()`
- **method** `ReputationRank getReputationRank(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> npcRef)`  
  _public_
- **method** `return getReputationRank(store, ref, reputationGroupId)`
- **method** `ReputationRank getReputationRank(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull String reputationGroupId)`  
  _public_
- **method** `ReputationRank getReputationRank(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> npcRef)`  
  _public_
- **ctor** `getReputationRank(store, ref, npc)`
- **ctor** `getReputationRank(store, npcRef)`
- **method** `return getReputationRankFromValue(value)`
- **method** `ReputationRank getReputationRankFromValue(int value)`  
  _public_
- **method** `return getReputationRankFromValue(value)`
- **ctor** `getReputationStats()`
- **method** `int getReputationValue(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> playerEntityRef, @Nonnull Ref<EntityStore> npcEntityRef)`  
  _public_
- **method** `int getReputationValue(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> playerEntityRef, @Nonnull String reputationGroupId)`  
  _public_
- **method** `return getReputationValue(store, reputationGroupId)`
- **method** `int getReputationValue(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> npcRef)`  
  _public_
- **method** `return getReputationValue(store, reputationGroupId)`
- **method** `int getReputationValue(@Nonnull Store<EntityStore> store, String reputationGroupId)`  
  _public_
- **ctor** `getReputationValue(store, ref, reputationGroupId)`
- **ctor** `getReputationValue(store, npcRef)`
- **method** `return getReputationValueForGroup(reputationData, reputationGroup)`
- **method** `return getReputationValueForGroup(reputationData, reputationGroup)`
- **method** `int getReputationValueForGroup(@Nonnull Object2IntMap<String> reputationData, @Nonnull ReputationGroup reputationGroup)`  
  _private_
- **ctor** `getResource(this.reputationDataResourceType)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(reputationGroup != null)`
- **ctor** `intValue()`
- **ctor** `registerResource(ReputationDataResource.class, "ReputationData", ReputationDataResource.CODEC)`
- **method** `public ReputationPlugin(@Nonnull JavaPluginInit init)`
- **method** `void setup()`  
  _protected_
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **method** `new UnsupportedOperationException("Not implemented!")`

