# builtin/portals/components/voidevent/VoidEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/components/voidevent/VoidEvent.java`

## Types

### class `VoidEvent`

```java
public class VoidEvent implements Component<EntityStore>
```

#### Fields

- `VoidEventStage activeStage`  
  _private_
- `VoidEvent clone`
- `return clone`
- `double MIN_BLOCKS_BETWEEN_SPAWNERS`  
  _final_
- `PortalGameplayConfig portalConfig`
- `SpatialHashGrid<Ref<EntityStore>> voidSpawners`  
  _private_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `get(PortalGameplayConfig.class)`
- **method** `VoidEventStage getActiveStage()`  
  _public_
- **method** `VoidEvent> getComponentType()`
- **method** `VoidEventConfig getConfig(World world)`  
  _public_
- **ctor** `getVoidEvent()`
- **ctor** `getVoidEventComponentType()`
- **method** `SpatialHashGrid<Ref<EntityStore>> getVoidSpawners()`  
  _public_
- **method** `void setActiveStage(@Nullable VoidEventStage activeStage)`  
  _public_
- **method** `new SpatialHashGrid(62.0D)`
- **method** `new VoidEvent()`

