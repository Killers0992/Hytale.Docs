# protocol/io/ProtocolException.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/ProtocolException.java`

## Types

### class `ProtocolException`

```java
public class ProtocolException extends RuntimeException /* */
```

#### Methods / Constructors

- **method** `ProtocolException arrayTooLong(@Nonnull String fieldName, int actual, int max)`  
  _static_
- **method** `ProtocolException arrayTooShort(@Nonnull String fieldName, int actual, int min)`  
  _static_
- **method** `ProtocolException bufferTooSmall(@Nonnull String fieldName, int required, int available)`  
  _static_
- **method** `ProtocolException dictionaryTooLarge(@Nonnull String fieldName, int actual, int max)`  
  _static_
- **method** `ProtocolException dictionaryTooSmall(@Nonnull String fieldName, int actual, int min)`  
  _static_
- **method** `ProtocolException duplicateKey(@Nonnull String fieldName, @Nonnull Object key)`  
  _static_
- **method** `ProtocolException invalidEnumValue(@Nonnull String enumName, int value)`  
  _static_
- **method** `ProtocolException invalidOffset(@Nonnull String fieldName, int offset, int bufferLength)`  
  _static_
- **method** `ProtocolException invalidVarInt(@Nonnull String fieldName)`  
  _static_
- **method** `ProtocolException negativeLength(@Nonnull String fieldName, int value)`  
  _static_
- **method** `public ProtocolException(@Nonnull String message)`
- **method** `public ProtocolException(@Nonnull String message, @Nonnull Throwable cause)`
- **method** `new ProtocolException(fieldName + ": array length " + fieldName + " exceeds maximum " + actual)`
- **method** `new ProtocolException(fieldName + ": string length " + fieldName + " exceeds maximum " + actual)`
- **method** `new ProtocolException(fieldName + ": dictionary count " + fieldName + " exceeds maximum " + actual)`
- **method** `new ProtocolException(fieldName + ": buffer too small, need " + fieldName + " bytes but only " + required + " available")`
- **method** `new ProtocolException(fieldName + ": invalid or incomplete VarInt")`
- **method** `new ProtocolException(fieldName + ": negative length " + fieldName)`
- **method** `new ProtocolException(typeName + ": unknown polymorphic type ID " + typeName)`
- **method** `new ProtocolException(fieldName + ": duplicate key '" + fieldName + "'")`
- **method** `new ProtocolException(enumName + ": invalid enum value " + enumName)`
- **method** `new ProtocolException(fieldName + ": array length " + fieldName + " is below minimum " + actual)`
- **method** `new ProtocolException(fieldName + ": string length " + fieldName + " is below minimum " + actual)`
- **method** `new ProtocolException(fieldName + ": dictionary count " + fieldName + " is below minimum " + actual)`
- **method** `ProtocolException stringTooLong(@Nonnull String fieldName, int actual, int max)`  
  _static_
- **method** `ProtocolException stringTooShort(@Nonnull String fieldName, int actual, int min)`  
  _static_
- **ctor** `super(message)`
- **ctor** `super(message, cause)`
- **method** `ProtocolException unknownPolymorphicType(@Nonnull String typeName, int typeId)`  
  _static_
- **method** `ProtocolException valueAboveMaximum(@Nonnull String fieldName, @Nonnull Object value, double max)`  
  _static_
- **method** `ProtocolException valueBelowMinimum(@Nonnull String fieldName, @Nonnull Object value, double min)`  
  _static_
- **method** `ProtocolException valueOutOfRange(@Nonnull String fieldName, @Nonnull Object value, double min, double max)`  
  _static_

