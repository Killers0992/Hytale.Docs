# builtin/creativehub/interactions/HubPortalInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/creativehub/interactions/HubPortalInteraction.java`

## Types

### class `HubPortalInteraction`

```java
public class HubPortalInteraction extends SimpleInstantInteraction
```

#### Fields

- `Archetype<EntityStore> archetype`
- `BuilderCodec<HubPortalInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `World currentWorld`
- `World defaultWorld`
- `CreativeHubEntityConfig hubEntityConfig`
- `World hubInstance`
- `String instanceTemplate`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `Transform originalPosition`
- `CreativeHubWorldConfig parentHubConfig`
- `World parentWorld`
- `PlayerWorldData> perWorldData`
- `PlayerWorldData> perWorldData`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `UUID playerUUID`
- `Ref<EntityStore> ref`
- `Transform spawnPoint`
- `Transform spawnPoint`
- `ISpawnProvider spawnProvider`
- `ISpawnProvider spawnProvider`
- `World targetWorld`
- `TransformComponent transformComponent`
- `Universe universe`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `PlayerWorldData worldData`
- `PlayerWorldData worldData`
- `CompletableFuture<World> worldFuture`
- `String worldGenType`  
  _private_
- `String worldName`  
  _private_

#### Methods / Constructors

- **ctor** `addPlayer(playerRefComponent, spawnPoint, Boolean.TRUE, Boolean.FALSE)`
- **ctor** `addPlayer(playerRefComponent, originalPosition, Boolean.TRUE, Boolean.FALSE)`
- **ctor** `addPlayer(playerRefComponent, null, Boolean.TRUE, Boolean.FALSE)`
- **ctor** `addPlayer(playerRefComponent, null, Boolean.TRUE, Boolean.FALSE)`
- **ctor** `addWorld(this.worldName, this.worldGenType, null)`
- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `disconnect("Failed to teleport - no world available")`
- **ctor** `execute(playerRefComponent::removeFromStore)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getArchetype(ref)`
- **ctor** `getCommandBuffer()`
- **ctor** `getDefaultWorld()`
- **ctor** `getEntity()`
- **ctor** `getLastPosition()`
- **ctor** `getPerWorldData()`
- **ctor** `getPerWorldData()`
- **ctor** `getSpawnProvider()`
- **ctor** `getSpawnProvider()`
- **ctor** `getUuid()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld(this.worldName)`
- **ctor** `if(targetWorld != null)`
- **ctor** `if(this.instanceTemplate != null)`
- **ctor** `if(parentWorld != null)`
- **ctor** `if(defaultWorld != null)`
- **ctor** `loadWorld(this.worldName)`
- **ctor** `requireNonNull(playerRefComponent)`
- **ctor** `spawnPermanentWorldFromTemplate(this.instanceTemplate, this.worldName)`
- **method** `void teleportToLoadedWorld(@Nonnull Ref<EntityStore> playerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull World targetWorld, @Nonnull Player playerComponent)`  
  _private_
- **method** `void teleportToLoadingWorld(@Nonnull Ref<EntityStore> playerRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull CompletableFuture<World> worldFuture, @Nonnull World originalWorld, @Nonnull Player playerComponent)`  
  _private_
- **method** `new Transform()`

