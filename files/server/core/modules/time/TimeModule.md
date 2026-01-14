# server/core/modules/time/TimeModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/time/TimeModule.java`

## Types

### class `TimeModule`

```java
public class TimeModule extends JavaPlugin /* */
```

#### Fields

- `ComponentRegistryProxy<EntityStore> entityStoreRegistry`
- `TimeModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_
- `TimeResource> timeResourceType`
- `WorldTimeResource> worldTimeResourceType`

#### Methods / Constructors

- **ctor** `build()`
- **method** `TimeModule get()`  
  _static_
- **ctor** `getEntityStoreRegistry()`
- **method** `TimeResource> getTimeResourceType()`
- **method** `WorldTimeResource> getWorldTimeResourceType()`
- **ctor** `registerResource(WorldTimeResource.class, WorldTimeResource::new)`
- **ctor** `registerResource(TimeResource.class, "Time", TimeResource.CODEC)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `public TimeModule(@Nonnull JavaPluginInit init)`

