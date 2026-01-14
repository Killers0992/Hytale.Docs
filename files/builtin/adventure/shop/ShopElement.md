# builtin/adventure/shop/ShopElement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/shop/ShopElement.java`

## Types

### class `ShopElement`

```java
public class ShopElement extends ChoiceElement /* */
```

#### Fields

- `BuilderCodec<ShopElement> CODEC`  
  _final_
- `int cost`  
  _protected_
- `String iconPath`  
  _protected_

#### Methods / Constructors

- **method** `void addButton(@Nonnull UICommandBuilder commandBuilder, UIEventBuilder eventBuilder, String selector, PlayerRef playerRef)`  
  _public_
- **ctor** `append("#ElementList", "Pages/ShopElementButton.ui")`
- **ctor** `build()`
- **method** `boolean canFulfillRequirements(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef)`  
  _public_
- **ctor** `canFulfillRequirements(store, ref, playerRef)`
- **ctor** `set(selector + " #Icon.Background", this.iconPath)`
- **ctor** `set(selector + " #Cost.Text", "" + this.cost)`

