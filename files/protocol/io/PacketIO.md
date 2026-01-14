# protocol/io/PacketIO.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/io/PacketIO.java`

## Types

### class `PacketIO`

```java
final class PacketIO
```

#### Fields

- `Charset ASCII`  
  _final_
- `short bits`
- `int bits`
- `byte[] bytes`
- `return bytes`
- `byte[] bytes`
- `byte[] bytes`
- `byte[] bytes`
- `byte[] bytes`
- `byte[] bytes`
- `byte[] bytes`
- `byte[] bytes`
- `char c`
- `int compressBound`
- `byte[] compressed`
- `int compressedSize`
- `int COMPRESSION_LEVEL`  
  _final_
- `byte[] decompressed`
- `long decompressedSize`
- `ByteBuf dst`
- `return dst`
- `ByteBuffer dstNio`
- `throw e`
- `int end`
- `int end`
- `int exp`
- `int floatBits`
- `int FRAME_HEADER_SIZE`  
  _final_
- `int h`
- `int i`
- `int i`
- `int i`
- `int i`
- `Integer id`
- `PacketRegistry.PacketInfo info`
- `PacketRegistry.PacketInfo info`
- `long l`
- `long leastSig`
- `int len`
- `int len`
- `return len`
- `int len`
- `< length`
- `< length`
- `< length`
- `int lengthIndex`
- `int mant`
- `long mostSig`
- `Packet packet`
- `return packet`
- `int packetId`
- `ByteBuf payload`
- `ByteBuf payloadBuf`
- `byte[] result`
- `return result`
- `short[] result`
- `return result`
- `float[] result`
- `return result`
- `int result`
- `int serializedSize`
- `int sign`
- `int sign`
- `byte[] srcBytes`
- `byte[] srcBytes`
- `ByteBuffer srcNio`
- `int srcSize`
- `Charset UTF8`  
  _final_
- `int val`
- `int varIntLen`

#### Methods / Constructors

- **ctor** `catch(ProtocolException e)`
- **ctor** `charAt(i)`
- **ctor** `compress(srcBytes, COMPRESSION_LEVEL)`
- **ctor** `compressBound(serializedSize)`
- **method** `int compressToBuffer(@Nonnull ByteBuf src, @Nonnull ByteBuf dst, int dstOffset, int maxDstSize)`  
  _static_
- **ctor** `decompress(dstNio, srcNio)`
- **method** `ByteBuf decompressFromBuffer(@Nonnull ByteBuf src, int srcOffset, int srcLength, int maxDecompressedSize)`  
  _static_
- **ctor** `ensureWritable(compressBound)`
- **method** `short floatToHalf(float f)`  
  _static_
- **ctor** `floatToRawIntBits(f)`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `for(; end < length && bytes[end] != 0; end++)`
- **ctor** `for(; end < length && bytes[end] != 0; end++)`
- **ctor** `for(int i = 0; i < s.length()`
- **ctor** `for(int i = data.length; i < length;)`
- **ctor** `getById(packetId)`
- **ctor** `getBytes(offset, bytes)`
- **ctor** `getBytes(offset, result)`
- **ctor** `getBytes(offset, bytes)`
- **ctor** `getBytes(offset, bytes)`
- **ctor** `getBytes(offset + varIntLen, bytes)`
- **ctor** `getBytes(StandardCharsets.US_ASCII)`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getBytes(StandardCharsets.US_ASCII)`
- **ctor** `getBytes(srcOffset, srcBytes)`
- **ctor** `getFloatLE(offset + i * 4)`
- **ctor** `getFrameContentSize(srcNio)`
- **ctor** `getFrameContentSize(srcBytes)`
- **ctor** `getId(packetClass)`
- **ctor** `getLong(offset)`
- **ctor** `getLong(offset + 8)`
- **ctor** `getShortLE(index)`
- **ctor** `getShortLE(offset + i * 2)`
- **method** `return halfToFloat(bits)`
- **method** `float halfToFloat(short half)`  
  _static_
- **ctor** `if(c < '')`
- **method** `else if(c < 'ࠀ')`
- **ctor** `if(value != null)`
- **ctor** `if(bytes.length > length)`
- **ctor** `if(value != null)`
- **ctor** `if(bytes.length > length)`
- **ctor** `if(bytes.length > maxLength)`
- **ctor** `if(bytes.length > maxLength)`
- **ctor** `if(exp == 0)`
- **method** `else if(exp == 31)`
- **ctor** `if(val >= 1199570944)`
- **ctor** `if(srcLength > maxDecompressedSize)`
- **ctor** `if(l < 0L)`
- **ctor** `if(l > maxDecompressedSize)`
- **ctor** `if(decompressedSize < 0L)`
- **ctor** `if(decompressedSize > maxDecompressedSize)`
- **ctor** `if(id == null)`
- **ctor** `if(compressedSize > 1677721600)`
- **ctor** `if(serializedSize > 1677721600)`
- **ctor** `if(info == null)`
- **method** `else if(payloadLength > 0)`
- **ctor** `intBitsToFloat(floatBits)`
- **ctor** `intValue()`
- **ctor** `length(buf, offset)`
- **ctor** `nioBuffer(srcOffset, srcLength)`
- **ctor** `peek(buf, offset)`
- **method** `new ProtocolException("Fixed ASCII string exceeds length: " + bytes.length + " > " + length)`
- **method** `new ProtocolException("Fixed UTF-8 string exceeds length: " + bytes.length + " > " + length)`
- **method** `new ProtocolException("String exceeds max bytes: " + bytes.length + " > " + maxLength)`
- **method** `new ProtocolException("String exceeds max bytes: " + bytes.length + " > " + maxLength)`
- **method** `new ProtocolException("Compressed size " + srcLength + " exceeds max decompressed size " + maxDecompressedSize)`
- **method** `new ProtocolException("Invalid Zstd frame or unknown content size")`
- **method** `new ProtocolException("Decompressed size " + l + " exceeds maximum " + maxDecompressedSize)`
- **method** `new ProtocolException("Invalid Zstd frame or unknown content size")`
- **method** `new ProtocolException("Decompressed size " + decompressedSize + " exceeds maximum " + maxDecompressedSize)`
- **method** `new ProtocolException("Unknown packet ID: " + packetId)`
- **ctor** `readableBytes()`
- **ctor** `readableBytes()`
- **ctor** `readableBytes()`
- **method** `byte[] readByteArray(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `byte[] readBytes(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `String readFixedAsciiString(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `String readFixedString(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `float[] readFloatArrayLE(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `Packet readFramedPacket(@Nonnull ByteBuf in, int payloadLength, @Nonnull PacketStatsRecorder statsRecorder)`  
  _static_
- **method** `return readFramedPacketWithInfo(in, payloadLength, info, statsRecorder)`
- **method** `Packet readFramedPacketWithInfo(@Nonnull ByteBuf in, int payloadLength, @Nonnull PacketRegistry.PacketInfo info, @Nonnull PacketStatsRecorder statsRecorder)`  
  _static_
- **method** `float readHalfLE(@Nonnull ByteBuf buf, int index)`  
  _static_
- **ctor** `readIntLE()`
- **ctor** `readRetainedSlice(payloadLength)`
- **method** `short[] readShortArrayLE(@Nonnull ByteBuf buf, int offset, int length)`  
  _static_
- **method** `UUID readUUID(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `String readVarAsciiString(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `String readVarString(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `return readVarString(buf, offset, StandardCharsets.UTF_8)`
- **method** `return readVarString(buf, offset, StandardCharsets.US_ASCII)`
- **method** `String readVarString(@Nonnull ByteBuf buf, int offset, Charset charset)`  
  _static_
- **ctor** `release()`
- **ctor** `release()`
- **ctor** `release()`
- **ctor** `serialize(payloadBuf)`
- **ctor** `setBytes(dstOffset, compressed)`
- **ctor** `setIntLE(lengthIndex, compressedSize)`
- **ctor** `setIntLE(lengthIndex, serializedSize)`
- **ctor** `skipBytes(payloadLength)`
- **ctor** `skipBytes(payloadLength)`
- **ctor** `skipBytes(payloadLength)`
- **method** `new String(bytes, 0, end, StandardCharsets.US_ASCII)`
- **method** `new String(bytes, 0, end, StandardCharsets.UTF_8)`
- **method** `new String(bytes, charset)`
- **method** `int stringSize(@Nonnull String s)`  
  _static_
- **method** `int utf8ByteLength(@Nonnull String s)`  
  _static_
- **ctor** `utf8ByteLength(s)`
- **method** `new UUID(mostSig, leastSig)`
- **ctor** `wrappedBuffer(decompressed)`
- **ctor** `write(buf, bytes.length)`
- **ctor** `write(buf, bytes.length)`
- **ctor** `writeByte(0)`
- **ctor** `writeBytes(bytes)`
- **ctor** `writeBytes(bytes)`
- **ctor** `writeBytes(bytes)`
- **ctor** `writeBytes(bytes)`
- **ctor** `writeBytes(payloadBuf)`
- **method** `void writeFixedAsciiString(@Nonnull ByteBuf buf, @Nullable String value, int length)`  
  _static_
- **method** `void writeFixedBytes(@Nonnull ByteBuf buf, @Nonnull byte[] data, int length)`  
  _static_
- **method** `void writeFixedString(@Nonnull ByteBuf buf, @Nullable String value, int length)`  
  _static_
- **method** `void writeFramedPacket(@Nonnull Packet packet, @Nonnull Class<? extends Packet> packetClass, @Nonnull ByteBuf out, @Nonnull PacketStatsRecorder statsRecorder)`  
  _static_
- **method** `void writeHalfLE(@Nonnull ByteBuf buf, float value)`  
  _static_
- **ctor** `writeIntLE(0)`
- **ctor** `writerIndex(result)`
- **ctor** `writerIndex()`
- **method** `void writeUUID(@Nonnull ByteBuf buf, @Nonnull UUID value)`  
  _static_
- **method** `void writeVarAsciiString(@Nonnull ByteBuf buf, @Nonnull String value, int maxLength)`  
  _static_
- **method** `void writeVarString(@Nonnull ByteBuf buf, @Nonnull String value, int maxLength)`  
  _static_
- **ctor** `writeZero(length - bytes.length)`
- **ctor** `writeZero(length)`
- **ctor** `writeZero(length - bytes.length)`
- **ctor** `writeZero(length)`

