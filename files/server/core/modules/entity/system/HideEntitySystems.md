# server/core/modules/entity/system/HideEntitySystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/HideEntitySystems.java`

## Types

### class `HideEntitySystems`

```java
public class HideEntitySystems
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `HiddenFromAdventurePlayers> hiddenFromAdventurePlayersComponentType`
- `Iterator<Ref<EntityStore>> iterator`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettingsComponent`
- `PlayerSettings> playerSettingsComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **ctor** `getComponent(index, this.playerSettingsComponentType)`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPlayerSettingsComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `hasNext()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `AdventurePlayerSystem`

```java
static class AdventurePlayerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `HiddenFromAdventurePlayers> hiddenFromAdventurePlayersComponentType`
- `Iterator<Ref<EntityStore>> iterator`
- `Player playerComponent`
- `Player> playerComponentType`
- `PlayerSettings playerSettingsComponent`
- `PlayerSettings> playerSettingsComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **ctor** `getComponent(index, this.playerSettingsComponentType)`
- **ctor** `getComponent(index, this.playerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPlayerSettingsComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `hasNext()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

