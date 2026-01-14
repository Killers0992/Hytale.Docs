# codec/exception/CodecException.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/exception/CodecException.java`

## Types

### class `CodecException`

```java
public class CodecException extends RuntimeException /* */
```

#### Fields

- `String message`  
  _final_

#### Methods / Constructors

- **method** `public CodecException(String message)`
- **method** `public CodecException(String message, Throwable cause)`
- **method** `public CodecException(String message, BsonValue bsonValue, @Nonnull ExtraInfo extraInfo, Throwable cause)`
- **method** `public CodecException(String message, RawJsonReader reader, @Nonnull ExtraInfo extraInfo, Throwable cause)`
- **method** `public CodecException(String message, Object obj, @Nonnull ExtraInfo extraInfo, Throwable cause)`
- **method** `String getMessage()`  
  _public_
- **ctor** `super(message)`
- **ctor** `super(message, cause)`

