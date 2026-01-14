# server/core/modules/entityui/EntityUIModule.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entityui/EntityUIModule.java`

## Types

### class `EntityUIModule`

```java
public class EntityUIModule extends JavaPlugin
```

#### Fields

- `EntityUIModule instance`  
  _static_
- `return instance`
- `PluginManifest MANIFEST`  
  _final_
- `UIComponentList> uiComponentListType`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EntityUIModule(@Nonnull JavaPluginInit init)`
- **method** `EntityUIModule get()`  
  _static_
- **method** `UIComponentList> getUIComponentListType()`
- **ctor** `getVisibleComponentType()`
- **method** `void onLoadedAssetsEvent(LoadedAssetsEvent<String, EntityUIComponent, IndexedLookupTableAssetMap<String, EntityUIComponent>> event)`  
  _private_
- **ctor** `register("EntityStat", EntityStatUIComponent.class, EntityStatUIComponent.CODEC)`
- **ctor** `register("CombatText", CombatTextUIComponent.class, CombatTextUIComponent.CODEC)`
- **ctor** `register("Scale", CombatTextUIComponentScaleAnimationEvent.class, CombatTextUIComponentScaleAnimationEvent.CODEC)`
- **ctor** `register("Position", CombatTextUIComponentPositionAnimationEvent.class, CombatTextUIComponentPositionAnimationEvent.CODEC)`
- **ctor** `register("Opacity", CombatTextUIComponentOpacityAnimationEvent.class, CombatTextUIComponentOpacityAnimationEvent.CODEC)`
- **ctor** `register(LoadedAssetsEvent.class, EntityUIComponent.class, this::onLoadedAssetsEvent)`
- **ctor** `registerComponent(UIComponentList.class, "UIComponentList", UIComponentList.CODEC)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`

