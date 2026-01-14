# builtin/model/ModelPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/model/ModelPlugin.java`

## Types

### class `ModelPlugin`

```java
public class ModelPlugin extends JavaPlugin
```

#### Fields

- `ModelAsset> map`
- `Model model`
- `ModelComponent modelComponent`
- `ModelAsset newModel`
- `Model oldModel`

#### Methods / Constructors

- **method** `void checkForModelUpdate(@Nonnull Map<String, ModelAsset> reloadedModelAssets, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **ctor** `getLoadedAssets()`
- **ctor** `getModel()`
- **ctor** `if(newModel != null)`
- **method** `public ModelPlugin(@Nonnull JavaPluginInit init)`
- **ctor** `register(LoadedAssetsEvent.class, ModelAsset.class, this::updateModelAssets)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **method** `void updateModelAssets(@Nonnull LoadedAssetsEvent<String, ModelAsset, DefaultAssetMap<String, ModelAsset>> event)`  
  _private_

