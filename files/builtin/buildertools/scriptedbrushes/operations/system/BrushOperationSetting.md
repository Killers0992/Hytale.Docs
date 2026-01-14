# builtin/buildertools/scriptedbrushes/operations/system/BrushOperationSetting.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/system/BrushOperationSetting.java`

## Types

### class `BrushOperationSetting`

```java
public class BrushOperationSetting
```

#### Fields

- `ArgumentType<T> argumentType`  
  _final_
- `T defaultValue`  
  _final_
- `String description`  
  _final_
- `String input`  
  _private_
- `String name`  
  _final_
- `T newValue`
- `ParseResult parseResult`
- `return parseResult`
- `return this`
- `return this`
- `String> toStringFunction`
- `T value`  
  _private_
- `Validator<T> valueValidator`  
  _final_

#### Methods / Constructors

- **ctor** `apply(this)`
- **method** `public BrushOperationSetting(String name, String description, T defaultValue, ArgumentType<T> argumentType)`
- **method** `public BrushOperationSetting(String name, String description, T defaultValue, ArgumentType<T> argumentType, Function<BrushOperationSetting<T>, String> toStringFunction)`
- **method** `public BrushOperationSetting(String name, String description, T defaultValue, ArgumentType<T> argumentType, @Nullable Validator<T> valueValidator, @Nullable Function<BrushOperationSetting<T>, String> toStringFunction)`
- **method** `ArgumentType<T> getArgumentType()`  
  _public_
- **method** `T getDefaultValue()`  
  _public_
- **method** `String getDescription()`  
  _public_
- **method** `String getInput()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `T getValue()`  
  _public_
- **method** `String getValueString()`  
  _public_
- **method** `Validator<T> getValueValidator()`  
  _public_
- **ctor** `if(this.toStringFunction != null)`
- **ctor** `parse(input, parseResult)`
- **method** `ParseResult parseAndSetValue(String[] input)`  
  _public_
- **method** `new ParseResult()`
- **method** `BrushOperationSetting<T> setValue(T value)`  
  _public_
- **method** `BrushOperationSetting<T> setValueUnsafe(String input, Object value)`  
  _public_
- **ctor** `this(name, description, defaultValue, argumentType, null, null)`
- **ctor** `this(name, description, defaultValue, argumentType, null, toStringFunction)`
- **ctor** `toString()`

