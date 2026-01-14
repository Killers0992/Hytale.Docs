# codec/lookup/ACodecMapCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/lookup/ACodecMapCodec.java`

## Types

### class `ACodecMapCodec`

```java
abstract class ACodecMapCodec extends Codec<? implements Codec<T>, ValidatableCodec<T>, InheritCodec<T>
```

### class `UnknownIdException`

```java
static class UnknownIdException extends CodecException
```

#### Methods / Constructors

- **ctor** `super(message)`
- **method** `public UnknownIdException(String message)`

### class `CodecPriority`

```java
final class CodecPriority extends Record
```

#### Fields

- `C codec`  
  _final_
- `Priority priority`  
  _final_

#### Methods / Constructors

- **method** `C codec()`  
  _public_
- **method** `private CodecPriority(C codec, Priority priority)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `Priority priority()`  
  _public_
- **method** `String toString()`  
  _final_

