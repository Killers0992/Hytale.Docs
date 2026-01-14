# builtin/creativehub/CreativeHubPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/creativehub/CreativeHubPlugin.java`

## Types

### class `CreativeHubPlugin`

```java
public class CreativeHubPlugin extends JavaPlugin
```

#### Fields

- `World> activeHubInstances`
- `Path assetPath`
- `return config`
- `CreativeHubEntityConfig> creativeHubEntityConfigComponentType`
- `CreativeHubEntityConfig existingHubConfig`
- `return existingInstance`
- `World existingWorld`
- `Stream<Path> files`
- `Holder<EntityStore> holder`
- `Holder<EntityStore> holder`
- `CreativeHubWorldConfig hubConfig`
- `CreativeHubEntityConfig hubEntityConfig`
- `CreativeHubEntityConfig hubEntityConfig`
- `World hubInstance`
- `return hubInstance`
- `World hubInstance`
- `World hubInstance`
- `World hubInstance`
- `CreativeHubPlugin instance`  
  _static_
- `return instance`
- `InstanceEntityConfig instanceConfig`
- `Message MESSAGE_HUB_RETURN_HINT`  
  _final_
- `return null`
- `CreativeHubWorldConfig parentHubConfig`
- `UUID parentUuid`
- `World parentWorld`
- `World parentWorld`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `Transform returnPoint`
- `ISpawnProvider spawnProvider`
- `long start`
- `World targetWorld`
- `Universe universe`
- `World world`
- `World world`
- `WorldConfig worldConfig`
- `Path worldPath`
- `UUID worldUuid`

#### Methods / Constructors

- **ctor** `addSuppressed(x2)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Throwable t$)`
- **ctor** `catch(Exception e)`
- **method** `void clearHubInstance(@Nonnull UUID parentWorldUuid)`  
  _public_
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `completedFuture(existingWorld)`
- **method** `public CreativeHubPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `ensureAndGet(holder)`
- **ctor** `ensureAndGet(holder)`
- **method** `CreativeHubPlugin get()`  
  _static_
- **ctor** `get()`
- **ctor** `get(holder)`
- **ctor** `get(worldConfig)`
- **method** `World getActiveHubInstance(@Nonnull World parentWorld)`  
  _public_
- **ctor** `getActiveHubInstance(parentWorld)`
- **method** `CreativeHubEntityConfig> getCreativeHubEntityConfigComponentType()`
- **ctor** `getHolder()`
- **ctor** `getHolder()`
- **ctor** `getInstanceAssetPath(instanceAssetName)`
- **method** `World getOrSpawnHubInstance(@Nonnull World parentWorld, @Nonnull CreativeHubWorldConfig hubConfig, @Nonnull Transform returnPoint)`  
  _public_
- **ctor** `getOrSpawnHubInstance(targetWorld, hubConfig, returnPoint)`
- **ctor** `getPlayerRef()`
- **ctor** `getSpawnProvider()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getValue()`
- **ctor** `getWorld(permanentWorldName)`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldConfig()`
- **ctor** `if(existingWorld != null)`
- **ctor** `if(files != null)`
- **ctor** `if(parentWorld != null)`
- **ctor** `if(targetWorld == null)`
- **ctor** `if(targetWorld == null)`
- **ctor** `if(parentWorld == null)`
- **ctor** `join()`
- **ctor** `loadWorld(permanentWorldName)`
- **ctor** `log("Failed to spawn hub instance")`
- **ctor** `log("Copying instance template %s to permanent world %s", instanceAssetName, permanentWorldName)`
- **ctor** `markChanged()`
- **ctor** `nanoTime()`
- **method** `void onPlayerAddToWorld(@Nonnull AddPlayerToWorldEvent event)`  
  _static_
- **method** `void onPlayerConnect(@Nonnull PlayerConnectEvent event)`  
  _static_
- **method** `void onWorldRemove(@Nonnull RemoveWorldEvent event)`  
  _static_
- **ctor** `register("HubPortal", HubPortalInteraction.class, HubPortalInteraction.CODEC)`
- **ctor** `registerComponent(CreativeHubEntityConfig.class, "CreativeHub", CreativeHubEntityConfig.CODEC)`
- **ctor** `registerGlobal(PlayerConnectEvent.class, CreativeHubPlugin::onPlayerConnect)`
- **ctor** `registerGlobal(RemoveWorldEvent.class, CreativeHubPlugin::onWorldRemove)`
- **ctor** `registerGlobal(AddPlayerToWorldEvent.class, CreativeHubPlugin::onPlayerAddToWorld)`
- **ctor** `remove(parentWorldUuid)`
- **ctor** `remove(InstanceWorldConfig.class)`
- **ctor** `resolve(permanentWorldName)`
- **method** `new RuntimeException("Failed to spawn hub instance", e)`
- **ctor** `setDeleteOnRemove(false)`
- **method** `void setup()`  
  _protected_
- **ctor** `setWorld(parentWorld)`
- **ctor** `setWorld(hubInstance)`
- **method** `CompletableFuture<World> spawnPermanentWorldFromTemplate(@Nonnull String instanceAssetName, @Nonnull String permanentWorldName)`  
  _public_
- **ctor** `super(init)`
- **method** `new Transform()`
- **ctor** `translation("server.creativehub.portal.returnHint")`
- **ctor** `walk(assetPath, FileUtil.DEFAULT_WALK_TREE_OPTIONS_ARRAY)`

