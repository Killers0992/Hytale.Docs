# codec/schema/config/StringSchema.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/config/StringSchema.java`

## Types

### class `StringSchema`

```java
public class StringSchema extends Schema /* */
```

#### Fields

- `BuilderCodec<StringSchema> CODEC`  
  _final_
- `BuilderCodec<CommonAsset> CODEC`  
  _final_
- `String const_`  
  _private_
- `String default_`  
  _private_
- `String[] enum_`  
  _private_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `CommonAsset hytaleCommonAsset`  
  _private_
- `String hytaleCosmeticAsset`  
  _private_
- `boolean isUIAsset`  
  _private_
- `Integer maxLength`  
  _private_
- `Integer minLength`  
  _private_
- `String pattern`  
  _private_
- `String requiredExtension`  
  _private_
- `String[] requiredRoots`  
  _private_
- `int result`
- `return result`
- `StringSchema s`
- `return s`
- `StringSchema that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `public CommonAsset(String requiredExtension, boolean isUIAsset, String... requiredRoots)`
- **method** `protected CommonAsset()`
- **method** `Schema constant(String c)`  
  _static_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `String getConst()`  
  _public_
- **method** `String getDefault()`  
  _public_
- **method** `String[] getEnum()`  
  _public_
- **method** `CommonAsset getHytaleCommonAsset()`  
  _public_
- **method** `String getHytaleCosmeticAsset()`  
  _public_
- **method** `Integer getMaxLength()`  
  _public_
- **method** `Integer getMinLength()`  
  _public_
- **method** `String getPattern()`  
  _public_
- **method** `String getRequiredExtension()`  
  _public_
- **method** `String[] getRequiredRoots()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **method** `new IllegalArgumentException("Pattern has flags set. Flags are not supported in schema.")`
- **method** `boolean isUIAsset()`  
  _public_
- **ctor** `pattern()`
- **method** `void setConst(String const_)`  
  _public_
- **ctor** `setConst(c)`
- **method** `void setDefault(String default_)`  
  _public_
- **method** `void setEnum(String[] enum_)`  
  _public_
- **method** `void setHytaleCommonAsset(CommonAsset hytaleCommonAsset)`  
  _public_
- **method** `void setHytaleCosmeticAsset(String hytaleCosmeticAsset)`  
  _public_
- **method** `void setMaxLength(int maxLength)`  
  _public_
- **method** `void setMinLength(int minLength)`  
  _public_
- **method** `void setPattern(String pattern)`  
  _public_
- **method** `void setPattern(@Nonnull Pattern pattern)`  
  _public_
- **method** `new StringSchema()`
- **ctor** `valueOf(minLength)`
- **ctor** `valueOf(maxLength)`

### class `CommonAsset`

```java
static class CommonAsset
```

#### Fields

- `BuilderCodec<CommonAsset> CODEC`  
  _final_
- `boolean isUIAsset`  
  _private_
- `String requiredExtension`  
  _private_
- `String[] requiredRoots`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CommonAsset(String requiredExtension, boolean isUIAsset, String... requiredRoots)`
- **method** `protected CommonAsset()`
- **method** `String getRequiredExtension()`  
  _public_
- **method** `String[] getRequiredRoots()`  
  _public_
- **method** `boolean isUIAsset()`  
  _public_

