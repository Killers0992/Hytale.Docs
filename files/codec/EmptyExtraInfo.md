# codec/EmptyExtraInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/EmptyExtraInfo.java`

## Types

### class `EmptyExtraInfo`

```java
public class EmptyExtraInfo extends ExtraInfo /* */
```

#### Fields

- `EmptyExtraInfo EMPTY`  
  _final_

#### Methods / Constructors

- **method** `void addUnknownKey(@Nonnull String key)`  
  _public_
- **ctor** `append("EmptyExtraInfo\n")`
- **method** `void appendDetailsTo(@Nonnull StringBuilder sb)`  
  _public_
- **method** `new EmptyExtraInfo()`
- **method** `private EmptyExtraInfo()`
- **ctor** `emptyList()`
- **method** `List<String> getUnknownKeys()`  
  _public_
- **method** `void ignoreUnusedKey(String key)`  
  _public_
- **method** `String peekKey()`  
  _public_
- **method** `String peekKey(char separator)`  
  _public_
- **method** `void popIgnoredUnusedKey()`  
  _public_
- **method** `void popKey()`  
  _public_
- **method** `void pushIntKey(int i)`  
  _public_
- **method** `void pushIntKey(int key, RawJsonReader reader)`  
  _public_
- **method** `void pushKey(String key)`  
  _public_
- **method** `void pushKey(String key, RawJsonReader reader)`  
  _public_
- **ctor** `super(2147483647, com.hypixel.hytale.codec.validation.ThrowingValidationResults::new)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

