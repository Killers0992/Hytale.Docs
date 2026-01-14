# server/core/util/io/ByteBufUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/io/ByteBufUtil.java`

## Types

### class `ByteBufUtil`

```java
public class ByteBufUtil
```

#### Fields

- `int after`
- `long[] arrayOfLong`
- `int before`
- `byte[] bytes`
- `return bytes`
- `int i`
- `int i`
- `int j`
- `int length`
- `int length`
- `int length`
- `int MAX_UNSIGNED_SHORT_VALUE`  
  _static_
- `long[] words`
- `long[] words`
- `int wordsInUse`
- `< wordsInUse`
- `int wordsInUse`
- `< wordsInUse`
- `< wordsInUse`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `for(int i = 0; i < wordsInUse; i++)`
- **ctor** `for(int j = 0; j < wordsInUse; j++)`
- **method** `byte[] getBytesRelease(@Nonnull ByteBuf buf)`  
  _static_
- **ctor** `getInt(bitset, BitSetUtil.WORDS_IN_USE_OFFSET)`
- **ctor** `getObject(bitset, BitSetUtil.WORDS_OFFSET)`
- **ctor** `getObject(bitset, BitSetUtil.WORDS_OFFSET)`
- **ctor** `if(UnsafeUtil.UNSAFE == null)`
- **ctor** `if(UnsafeUtil.UNSAFE == null)`
- **ctor** `if(wordsInUse > words.length)`
- **method** `new IllegalArgumentException("String is too large")`
- **method** `new IllegalArgumentException("Serialized string is too large")`
- **method** `new IllegalArgumentException("length is too large")`
- **ctor** `putInt(bitset, BitSetUtil.WORDS_IN_USE_OFFSET, wordsInUse)`
- **ctor** `putObject(bitset, BitSetUtil.WORDS_OFFSET, words)`
- **method** `void readBitSet(@Nonnull ByteBuf buf, @Nonnull BitSet bitset)`  
  _static_
- **method** `byte[] readByteArray(@Nonnull ByteBuf buf)`  
  _static_
- **ctor** `readBytes(bytes)`
- **ctor** `readInt()`
- **ctor** `readLong()`
- **ctor** `readLong()`
- **method** `int readNumber(@Nonnull ByteBuf buf, int bytes)`  
  _static_
- **ctor** `readUnsignedShort()`
- **ctor** `readUnsignedShort()`
- **method** `String readUTF(@Nonnull ByteBuf buf)`  
  _static_
- **ctor** `release()`
- **ctor** `switch(bytes)`
- **ctor** `switch(bytes)`
- **ctor** `toLongArray()`
- **ctor** `toString()`
- **method** `void writeBitSet(@Nonnull ByteBuf buf, @Nonnull BitSet bitset)`  
  _static_
- **ctor** `writeByte(value)`
- **method** `void writeByteArray(@Nonnull ByteBuf buf, @Nonnull byte[] arr)`  
  _static_
- **ctor** `writeByteArray(buf, arr, 0, arr.length)`
- **method** `void writeByteArray(@Nonnull ByteBuf buf, byte[] arr, int src, int length)`  
  _static_
- **ctor** `writeBytes(arr, src, length)`
- **ctor** `writeCharSequence(string, StandardCharsets.UTF_8)`
- **ctor** `writeInt(value)`
- **ctor** `writeInt(wordsInUse)`
- **ctor** `writeLong(words[i])`
- **method** `void writeNumber(@Nonnull ByteBuf buf, int bytes, int value)`  
  _static_
- **ctor** `writerIndex()`
- **ctor** `writerIndex()`
- **ctor** `writerIndex(before)`
- **ctor** `writerIndex(after)`
- **ctor** `writeShort(-1)`
- **ctor** `writeShort(length)`
- **ctor** `writeShort(length)`
- **ctor** `writeShort(value)`
- **method** `void writeUTF(@Nonnull ByteBuf buf, @Nonnull String string)`  
  _static_

