# builtin/asseteditor/util/AssetPathUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/asseteditor/util/AssetPathUtil.java`

## Types

### class `AssetPathUtil`

```java
public class AssetPathUtil
```

#### Fields

- `String baseFileName`
- `int codePoint`
- `String DIR_COMMON`  
  _final_
- `String DIR_SERVER`  
  _final_
- `Path EMPTY_PATH`  
  _final_
- `int extensionIndex`
- `return false`
- `return false`
- `String FILE_EXTENSION_JSON`  
  _final_
- `String fileName`
- `String fileName`
- `return fileName`
- `int i`
- `Pattern INVALID_FILENAME_CHAR_REGEX`  
  _final_
- `Path PATH_DIR_COMMON`  
  _final_
- `Path PATH_DIR_SERVER`  
  _final_
- `int pos`
- `String[] RESERVED_NAMES`  
  _final_
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `String UNIX_FILE_SEPARATOR`  
  _final_

#### Methods / Constructors

- **ctor** `codePointAt(i)`
- **ctor** `compile("[<>:\"|?*/\\\\]")`
- **ctor** `for(int i = 0; i < fileName.length()`
- **ctor** `for(String str : RESERVED_NAMES)`
- **ctor** `get("Common", new String[0])`
- **ctor** `get("Server", new String[0])`
- **method** `String getIdFromPath(@Nonnull Path path)`  
  _static_
- **ctor** `indexOf('.')`
- **method** `boolean isInvalidFileName(@Nonnull Path path)`  
  _static_
- **ctor** `lastIndexOf('.')`
- **ctor** `of("", new String[0])`
- **method** `String removeInvalidFileNameChars(String name)`  
  _static_
- **ctor** `replaceAll("")`
- **ctor** `substring(0, pos)`
- **ctor** `substring(0, extensionIndex)`
- **ctor** `switch(codePoint)`
- **ctor** `toString()`
- **ctor** `toString()`

