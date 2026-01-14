# server/core/plugin/PluginListPageManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/plugin/PluginListPageManager.java`

## Types

### class `PluginListPageManager`

```java
public class PluginListPageManager
```

#### Fields

- `List<PluginListPage> activePages`  
  _final_
- `boolean descriptiveOnly`  
  _public_
- `PluginListPageManager instance`  
  _static_
- `return instance`
- `PluginBase plugin`

#### Methods / Constructors

- **ctor** `add(page)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `void deregisterPluginListPage(@Nonnull PluginListPage page)`  
  _public_
- **method** `PluginListPageManager get()`  
  _static_
- **ctor** `get(pluginIdentifier)`
- **method** `SessionSettings> getComponentType()`
- **ctor** `getSessionSettingsComponentType()`
- **method** `void notifyPluginChange(@Nonnull Map<PluginIdentifier, PluginBase> plugins, @Nonnull PluginIdentifier pluginIdentifier)`  
  _public_
- **method** `public PluginListPageManager()`
- **method** `void registerPluginListPage(@Nonnull PluginListPage page)`  
  _public_
- **ctor** `remove(page)`
- **method** `public SessionSettings()`
- **method** `public SessionSettings(boolean descriptiveOnly)`
- **method** `new SessionSettings(this.descriptiveOnly)`

### class `SessionSettings`

```java
static class SessionSettings implements Component<EntityStore> /* */
```

#### Fields

- `boolean descriptiveOnly`  
  _public_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `SessionSettings> getComponentType()`
- **ctor** `getSessionSettingsComponentType()`
- **method** `public SessionSettings()`
- **method** `public SessionSettings(boolean descriptiveOnly)`
- **method** `new SessionSettings(this.descriptiveOnly)`

