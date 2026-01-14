# builtin/ambience/AmbiencePlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/ambience/AmbiencePlugin.java`

## Types

### class `AmbiencePlugin`

```java
public class AmbiencePlugin extends JavaPlugin
```

#### Fields

- `AmbienceResource> ambienceResourceType`
- `AmbienceTracker> ambienceTrackerComponentType`
- `AmbientEmitterComponent> ambientEmitterComponentType`
- `Model ambientEmitterModel`  
  _private_
- `String ambientEmitterModel`  
  _private_
- `String ambientEmitterModelId`
- `BuilderCodec<AmbiencePluginConfig> CODEC`  
  _final_
- `Config<AmbiencePluginConfig> config`  
  _final_
- `AmbiencePluginConfig config`
- `String DEFAULT_AMBIENT_EMITTER_MODEL`  
  _final_
- `return instance`
- `AmbiencePlugin instance`  
  _static_
- `ModelAsset modelAsset`
- `ModelAsset> modelAssetMap`

#### Methods / Constructors

- **method** `public AmbiencePlugin(@Nonnull JavaPluginInit init)`
- **ctor** `build()`
- **ctor** `createUnitScaleModel(modelAsset)`
- **method** `AmbiencePlugin get()`  
  _static_
- **ctor** `get()`
- **method** `AmbienceResource> getAmbienceResourceType()`
- **method** `AmbienceTracker> getAmbienceTrackerComponentType()`
- **method** `AmbientEmitterComponent> getAmbientEmitterComponentType()`
- **method** `Model getAmbientEmitterModel()`  
  _public_
- **ctor** `getAsset(ambientEmitterModelId)`
- **ctor** `getAsset("NPC_Spawn_Marker")`
- **ctor** `getAssetMap()`
- **ctor** `if(modelAsset == null)`
- **ctor** `if(modelAsset == null)`
- **ctor** `log("Ambient emitter model %s does not exist")`
- **ctor** `registerComponent(AmbienceTracker.class, AmbienceTracker::new)`
- **ctor** `registerComponent(AmbientEmitterComponent.class, "AmbientEmitter", AmbientEmitterComponent.CODEC)`
- **ctor** `registerResource(AmbienceResource.class, AmbienceResource::new)`
- **method** `void setup()`  
  _protected_
- **method** `void start()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `withConfig("AmbiencePlugin", AmbiencePluginConfig.CODEC)`

### class `AmbiencePluginConfig`

```java
static class AmbiencePluginConfig
```

#### Fields

- `String ambientEmitterModel`  
  _private_
- `BuilderCodec<AmbiencePluginConfig> CODEC`  
  _final_

#### Methods / Constructors

- **ctor** `build()`

