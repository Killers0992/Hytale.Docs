# protocol/PacketRegistry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/PacketRegistry.java`

## Types

### class `PacketRegistry`

```java
final class PacketRegistry
```

### class `PacketInfo`

```java
final class PacketInfo extends Record
```

#### Fields

- `boolean compressed`  
  _final_
- `Packet> deserialize`
- `int fixedBlockSize`  
  _final_
- `int id`  
  _final_
- `int maxSize`  
  _final_
- `String name`  
  _final_
- `Packet> type`
- `ValidationResult> validate`

#### Methods / Constructors

- **method** `boolean compressed()`  
  _public_
- **method** `Packet> deserialize()`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int fixedBlockSize()`  
  _public_
- **method** `int hashCode()`  
  _final_
- **method** `int id()`  
  _public_
- **method** `int maxSize()`  
  _public_
- **method** `String name()`  
  _public_
- **method** `public PacketInfo(int id, @Nonnull String name, @Nonnull Class<? extends Packet> type, int fixedBlockSize, int maxSize, boolean compressed, @Nonnull BiFunction<ByteBuf, Integer, ValidationResult> validate, @Nonnull BiFunction<ByteBuf, Integer, Packet> deserialize)`
- **method** `String toString()`  
  _final_
- **method** `Packet> type()`
- **method** `ValidationResult> validate()`

