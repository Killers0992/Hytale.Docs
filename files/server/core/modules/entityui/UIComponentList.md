# server/core/modules/entityui/UIComponentList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entityui/UIComponentList.java`

## Types

### class `UIComponentList`

```java
public class UIComponentList implements Component<EntityStore> /* */
```

#### Fields

- `int assetCount`
- `< assetCount`
- `EntityUIComponent> assetMap`
- `BuilderCodec<UIComponentList> CODEC`  
  _final_
- `int[] componentIds`  
  _protected_
- `String[] components`  
  _protected_
- `int index`
- `int oldLength`

#### Methods / Constructors

- **ctor** `afterDecode(list -> { list.componentIds = ArrayUtil.EMPTY_INT_ARRAY; list.update()`
- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **ctor** `copyOf(this.componentIds, assetCount)`
- **ctor** `for(int index = oldLength; index < assetCount; index++)`
- **ctor** `getAssetMap()`
- **method** `int[] getComponentIds()`  
  _public_
- **method** `UIComponentList> getComponentType()`
- **ctor** `getNextIndex()`
- **ctor** `getUIComponentListType()`
- **ctor** `if(oldLength <= assetCount)`
- **method** `public UIComponentList()`
- **method** `public UIComponentList(@Nonnull UIComponentList other)`
- **method** `new UIComponentList(this)`
- **method** `void update()`  
  _public_

