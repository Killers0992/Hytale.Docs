# server/npc/asset/builder/BuilderContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderContext.java`

## Types

### interface `BuilderContext`

```java
public interface BuilderContext
```

#### Fields

- `String label`
- `BuilderContext owner`
- `BuilderContext owner`
- `StringBuilder stringBuilder`

#### Methods / Constructors

- **ctor** `append('|')`
- **ctor** `append(label)`
- **method** `void getBreadCrumbs(@Nonnull StringBuilder stringBuilder)`  
  _default_
- **ctor** `getBreadCrumbs(stringBuilder)`
- **method** `String getBreadCrumbs()`  
  _default_
- **ctor** `getBreadCrumbs(stringBuilder)`
- **method** `String getLabel()`
- **ctor** `getLabel()`
- **method** `BuilderContext getOwner()`
- **ctor** `getOwner()`
- **ctor** `getOwner()`
- **method** `Builder<?> getParent()`  
  _default_
- **method** `void setCurrentStateName(String name)`  
  _default_
- **method** `new StringBuilder(80)`
- **ctor** `toString()`

