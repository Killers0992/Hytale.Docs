# builtin/commandmacro/MacroCommandBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/commandmacro/MacroCommandBuilder.java`

## Types

### class `MacroCommandBuilder`

```java
public class MacroCommandBuilder implements JsonAssetWithMap<String, DefaultAssetMap<String, MacroCommandBuilder>> /* */
```

#### Fields

- `String[] aliases`  
  _private_
- `MacroCommandBuilder> CODEC`
- `String[] commands`  
  _private_
- `AssetExtraInfo.Data data`  
  _private_
- `String description`  
  _private_
- `String id`  
  _private_
- `MacroCommandBase macroCommandBase`
- `String name`  
  _private_
- `return null`
- `MacroCommandParameter[] parameters`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `CommandRegistration createAndRegisterCommand(@Nonnull MacroCommandBuilder builder)`  
  _static_
- **method** `String getId()`  
  _public_
- **method** `String getName()`  
  _public_
- **ctor** `if(builder.name == null)`
- **method** `new MacroCommandBase(builder.name, builder.aliases, builder.description, builder.parameters, builder.commands)`

