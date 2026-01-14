# builtin/portals/PortalsPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/PortalsPlugin.java`

## Types

### class `PortalsPlugin`

```java
public class PortalsPlugin extends JavaPlugin
```

#### Fields

- `int count`
- `return count`
- `PortalsPlugin instance`  
  _static_
- `return instance`
- `int MAX_CONCURRENT_FRAGMENTS`  
  _final_
- `PortalGameplayConfig portalConfig`
- `PortalDevice> portalDeviceComponentType`
- `PortalWorld> portalResourceType`
- `VoidEvent> voidEventComponentType`
- `VoidSpawner> voidPortalComponentType`
- `Collection<World> worlds`
- `World> worlds`

#### Methods / Constructors

- **method** `int countActiveFragments()`  
  _public_
- **ctor** `for(World world : worlds)`
- **ctor** `get(PortalGameplayConfig.class)`
- **method** `PortalsPlugin getInstance()`  
  _static_
- **method** `PortalDevice> getPortalDeviceComponentType()`
- **method** `PortalWorld> getPortalResourceType()`
- **method** `VoidEvent> getVoidEventComponentType()`
- **method** `VoidSpawner> getVoidPortalComponentType()`
- **ctor** `getWorlds()`
- **ctor** `if(portalConfig != null)`
- **method** `public PortalsPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `register("PortalReturn", ReturnPortalInteraction.class, ReturnPortalInteraction.CODEC)`
- **ctor** `registerComponent(PortalDevice.class, "Portal", PortalDevice.CODEC)`
- **ctor** `registerComponent(VoidEvent.class, VoidEvent::new)`
- **ctor** `registerComponent(VoidSpawner.class, VoidSpawner::new)`
- **ctor** `registerGlobal(RemoveWorldEvent.class, this::turnOffPortalWhenWorldRemoved)`
- **ctor** `registerResource(PortalWorld.class, PortalWorld::new)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `void turnOffPortalWhenWorldRemoved(RemoveWorldEvent event)`  
  _private_
- **ctor** `values()`

