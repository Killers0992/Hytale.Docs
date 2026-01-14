# server/core/modules/entity/stamina/StaminaModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/stamina/StaminaModule.java`

## Types

### class `StaminaModule`

```java
public class StaminaModule extends JavaPlugin
```

#### Fields

- `StaminaModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_
- `SprintStaminaRegenDelay> sprintRegenDelayResourceType`

#### Methods / Constructors

- **ctor** `build()`
- **method** `StaminaModule get()`  
  _static_
- **method** `SprintStaminaRegenDelay> getSprintRegenDelayResourceType()`
- **ctor** `invalidateResources()`
- **method** `void onGameplayConfigsLoaded(LoadedAssetsEvent<String, GameplayConfig, AssetMap<String, GameplayConfig>> event)`  
  _static_
- **ctor** `register(LoadedAssetsEvent.class, GameplayConfig.class, StaminaModule::onGameplayConfigsLoaded)`
- **ctor** `registerResource(SprintStaminaRegenDelay.class, SprintStaminaRegenDelay::new)`
- **method** `void setup()`  
  _protected_
- **method** `public StaminaModule(@Nonnull JavaPluginInit init)`
- **ctor** `super(init)`

