# server/npc/asset/builder/holder/ArrayHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/holder/ArrayHolder.java`

## Types

### class `ArrayHolder`

```java
abstract class ArrayHolder extends ValueHolder /* */
```

#### Fields

- `StringBuilder errorString`
- `int maxLength`  
  _protected_
- `int minLength`  
  _protected_

#### Methods / Constructors

- **ctor** `append(": Invalid array size in array holder (Should be ")`
- **ctor** `append(this.minLength)`
- **ctor** `append(this.maxLength)`
- **ctor** `append(this.minLength)`
- **method** `public ArrayHolder(ValueType valueType)`
- **ctor** `if(length < this.minLength || length > this.maxLength)`
- **ctor** `if(this.minLength == this.maxLength)`
- **method** `else if(this.maxLength < Integer.MAX_VALUE)`
- **method** `new IllegalArgumentException("Illegal length for array in array holder specified")`
- **method** `new IllegalArgumentException("Illegal minimum length for array in array holder specified")`
- **method** `void readJSON(@Nonnull JsonElement requiredJsonElement, int minLength, int maxLength, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **ctor** `readJSON(requiredJsonElement, name, builderParameters)`
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, double[] defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, String[] defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **method** `void readJSON(JsonElement optionalJsonElement, int minLength, int maxLength, boolean[] defaultValue, String name, @Nonnull BuilderParameters builderParameters)`  
  _protected_
- **ctor** `setLength(minLength, maxLength)`
- **ctor** `setLength(minLength, maxLength)`
- **ctor** `setLength(minLength, maxLength)`
- **ctor** `setLength(minLength, maxLength)`
- **method** `void setLength(int minLength, int maxLength)`  
  _protected_
- **method** `void setLength(int length)`  
  _protected_
- **ctor** `setLength(length, length)`
- **method** `new StringBuilder(100)`
- **ctor** `super(valueType)`
- **method** `void validateLength(int length)`  
  _protected_

