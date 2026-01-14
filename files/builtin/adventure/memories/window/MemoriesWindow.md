# builtin/adventure/memories/window/MemoriesWindow.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/window/MemoriesWindow.java`

## Types

### class `MemoriesWindow`

```java
public class MemoriesWindow extends Window
```

#### Fields

- `Set<Memory>> allMemories`
- `JsonArray array`
- `String category`
- `String iconPath`
- `String memoryCategoryIconBasePath`
- `return null`
- `JsonObject obj`
- `PlayerMemories playerMemories`
- `Ref<EntityStore> ref`
- `return true`
- `JsonObject windowData`  
  _final_

#### Methods / Constructors

- **ctor** `addProperty("icon", iconPath)`
- **ctor** `addProperty("categoryIcon", category)`
- **ctor** `getAllMemories()`
- **ctor** `GetCategoryIconPathForMemory(memory)`
- **method** `String GetCategoryIconPathForMemory(@Nonnull Memory memory)`  
  _static_
- **method** `JsonObject getData()`  
  _public_
- **ctor** `getIconPath()`
- **ctor** `getReference()`
- **ctor** `if(playerMemories != null)`
- **ctor** `if(category != null)`
- **ctor** `invalidate()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `public MemoriesWindow()`
- **method** `void onClose0()`  
  _public_
- **method** `boolean onOpen0()`  
  _public_
- **ctor** `super(WindowType.Memories)`

