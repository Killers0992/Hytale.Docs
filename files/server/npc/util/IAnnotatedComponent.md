# server/npc/util/IAnnotatedComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/IAnnotatedComponent.java`

## Types

### interface `IAnnotatedComponent`

```java
public interface IAnnotatedComponent
```

#### Fields

- `int index`
- `String label`
- `IAnnotatedComponent parent`
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `append('|')`
- **ctor** `append(label)`
- **method** `void getBreadCrumbs(@Nonnull StringBuilder sb)`  
  _default_
- **ctor** `getBreadCrumbs(sb)`
- **method** `String getBreadCrumbs()`  
  _default_
- **ctor** `getBreadCrumbs(sb)`
- **method** `int getIndex()`
- **ctor** `getIndex()`
- **method** `void getInfo(Role paramRole, ComponentInfo paramComponentInfo)`
- **method** `String getLabel()`  
  _default_
- **ctor** `getLabel()`
- **method** `IAnnotatedComponent getParent()`
- **ctor** `getParent()`
- **ctor** `getSimpleName()`
- **method** `void setContext(IAnnotatedComponent paramIAnnotatedComponent, int paramInt)`
- **method** `new StringBuilder()`
- **ctor** `toString()`

