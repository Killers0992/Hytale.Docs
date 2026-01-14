# builtin/commandmacro/MacroCommandPlugin.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/commandmacro/MacroCommandPlugin.java`

## Types

### class `MacroCommandPlugin`

```java
public class MacroCommandPlugin extends JavaPlugin /* */
```

#### Fields

- `CommandRegistration commandRegistration`
- `MacroCommandPlugin instance`  
  _static_
- `return instance`
- `CommandRegistration> macroCommandRegistrations`

#### Methods / Constructors

- **ctor** `createAndRegisterCommand(value)`
- **method** `MacroCommandPlugin get()`  
  _static_
- **method** `void loadCommandMacroAsset(@Nonnull LoadedAssetsEvent<String, MacroCommandBuilder, DefaultAssetMap<String, MacroCommandBuilder>> event)`  
  _public_
- **method** `public MacroCommandPlugin(@Nonnull JavaPluginInit init)`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `register(LoadedAssetsEvent.class, MacroCommandBuilder.class, this::loadCommandMacroAsset)`
- **method** `void setup()`  
  _protected_
- **ctor** `super(init)`
- **ctor** `unregister()`

