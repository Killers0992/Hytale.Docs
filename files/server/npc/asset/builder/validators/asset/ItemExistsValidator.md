# server/npc/asset/builder/validators/asset/ItemExistsValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/asset/ItemExistsValidator.java`

## Types

### class `ItemExistsValidator`

```java
public class ItemExistsValidator extends AssetValidator
```

#### Fields

- `boolean allowDroplist`  
  _private_
- `ItemExistsValidator DEFAULT_INSTANCE`  
  _final_
- `return DEFAULT_INSTANCE`
- `String DROPLIST_PREFIX`  
  _final_
- `return false`
- `boolean requireBlock`  
  _private_

#### Methods / Constructors

- **method** `String errorMessage(String item, String attributeName)`  
  _public_
- **method** `String getAssetName()`  
  _public_
- **method** `String getDomain()`  
  _public_
- **ctor** `getSimpleName()`
- **method** `new ItemExistsValidator()`
- **method** `private ItemExistsValidator()`
- **method** `private ItemExistsValidator(boolean requireBlock, boolean allowDroplist)`
- **method** `private ItemExistsValidator(EnumSet<AssetValidator.Config> config, boolean requireBlock, boolean allowDroplist)`
- **method** `new ItemExistsValidator(true, false)`
- **method** `new ItemExistsValidator(false, true)`
- **method** `new ItemExistsValidator(config, false, false)`
- **method** `new ItemExistsValidator(config, false, true)`
- **ctor** `itemKeyExists(item)`
- **method** `ItemExistsValidator orDroplist()`  
  _static_
- **method** `ItemExistsValidator orDroplistWithConfig(EnumSet<AssetValidator.Config> config)`  
  _static_
- **method** `ItemExistsValidator requireBlock()`  
  _static_
- **method** `ItemExistsValidator required()`  
  _static_
- **ctor** `super(config)`
- **method** `boolean test(String item)`  
  _public_
- **method** `ItemExistsValidator withConfig(EnumSet<AssetValidator.Config> config)`  
  _static_

