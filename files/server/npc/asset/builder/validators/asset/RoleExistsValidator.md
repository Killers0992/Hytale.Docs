# server/npc/asset/builder/validators/asset/RoleExistsValidator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/validators/asset/RoleExistsValidator.java`

## Types

### class `RoleExistsValidator`

```java
public class RoleExistsValidator extends AssetValidator /* */
```

#### Fields

- `RoleExistsValidator DEFAULT_INSTANCE`  
  _final_
- `return DEFAULT_INSTANCE`

#### Methods / Constructors

- **method** `String errorMessage(String role, String attributeName)`  
  _public_
- **method** `String getAssetName()`  
  _public_
- **method** `String getDomain()`  
  _public_
- **ctor** `hasRoleName(role)`
- **method** `RoleExistsValidator required()`  
  _static_
- **method** `new RoleExistsValidator()`
- **method** `private RoleExistsValidator()`
- **method** `private RoleExistsValidator(EnumSet<AssetValidator.Config> config)`
- **method** `new RoleExistsValidator(config)`
- **ctor** `super(config)`
- **method** `boolean test(String role)`  
  _public_
- **method** `RoleExistsValidator withConfig(EnumSet<AssetValidator.Config> config)`  
  _static_

