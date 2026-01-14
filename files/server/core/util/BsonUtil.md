# server/core/util/BsonUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/BsonUtil.java`

## Types

### class `BsonUtil`

```java
public class BsonUtil
```

#### Fields

- `byte[] arrayOfByte`
- `return arrayOfByte`
- `BasicFileAttributes attributes`
- `BasicFileAttributes attributes`
- `BasicFileAttributes attributes`
- `BasicOutputBuffer bob`
- `BsonDocumentCodec BSON_DOCUMENT_CODEC`  
  _final_
- `BsonValue bsonValue`
- `BasicOutputBuffer buffer`
- `byte[] bytes`
- `byte[] bytes`
- `BsonDocumentCodec codec`  
  _final_
- `String contentsString`
- `DecoderContext decoderContext`  
  _final_
- `BsonDocument document`
- `EncoderContext encoderContext`  
  _final_
- `ExtraInfo extraInfo`
- `Path file`
- `CompletableFuture<BsonDocument> future`
- `String json`
- `JsonElement jsonElement`
- `return jsonElement`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `Path parent`
- `Path parent`
- `Path resolve`
- `Path resolve`
- `Path resolve`
- `JsonWriterSettings SETTINGS`  
  _final_
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `StringWriter writer`
- `StringWriter writer`
- `BufferedWriter writer`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `asDocument()`
- **method** `new BasicOutputBuffer()`
- **method** `new BasicOutputBuffer()`
- **method** `new BsonDocumentCodec()`
- **method** `new BsonDocumentCodec()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException ignored)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException ignored)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `encode(value, extraInfo)`
- **ctor** `failedFuture(e)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `getParent(file)`
- **ctor** `getParent(path)`
- **ctor** `log("Error loading file %s, file was found to be entirely empty", file)`
- **ctor** `log("Error loading backup file %s, file was found to be entirely empty", file)`
- **ctor** `log("Loading %s backup file for %s!", file, fileOrig)`
- **ctor** `logOrThrowValidatorExceptions(logger)`
- **ctor** `move(file, resolve, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `move(file, resolve, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `move(path, resolve, new CopyOption[] { StandardCopyOption.REPLACE_EXISTING })`
- **ctor** `newBufferedWriter(path, new OpenOption[] { StandardOpenOption.WRITE, StandardOpenOption.CREATE })`
- **ctor** `parse(contentsString)`
- **ctor** `readAttributes(file, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **ctor** `readAttributes(file, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **ctor** `readAttributes(file, BasicFileAttributes.class, new java.nio.file.LinkOption[0])`
- **method** `CompletableFuture<BsonDocument> readDocument(@Nonnull Path file)`  
  _static_
- **method** `return readDocument(file, true)`
- **method** `CompletableFuture<BsonDocument> readDocument(@Nonnull Path file, boolean backup)`  
  _static_
- **method** `return readDocumentBak(file)`
- **method** `return readDocumentBak(file)`
- **method** `CompletableFuture<BsonDocument> readDocumentBak(@Nonnull Path fileOrig)`  
  _static_
- **method** `BsonDocument readDocumentNow(@Nonnull Path file)`  
  _static_
- **method** `BsonDocument readFromBinaryStream(@Nonnull ByteBuf buf)`  
  _static_
- **method** `BsonDocument readFromBuffer(@Nullable ByteBuffer buf)`  
  _static_
- **method** `BsonDocument readFromBytes(@Nullable byte[] buf)`  
  _static_
- **ctor** `readString(file)`
- **method** `new RuntimeException(e)`
- **method** `new StringWriter()`
- **method** `new StringWriter()`
- **ctor** `thenApply(BsonDocument::parse)`
- **ctor** `thenApply(BsonDocument::parse)`
- **ctor** `toByteArray()`
- **ctor** `toByteArray()`
- **ctor** `toJson(document)`
- **method** `String toJson(BsonDocument document)`  
  _static_
- **ctor** `toString()`
- **method** `JsonElement translateBsonToJson(BsonDocument value)`  
  _static_
- **method** `BsonValue translateJsonToBson(@Nonnull JsonElement element)`  
  _static_
- **method** `CompletableFuture<Void> writeDocument(@Nonnull Path file, BsonDocument document)`  
  _static_
- **method** `return writeDocument(file, document, true)`
- **method** `CompletableFuture<Void> writeDocument(@Nonnull Path file, BsonDocument document, boolean backup)`  
  _static_
- **method** `CompletableFuture<Void> writeDocumentBytes(@Nonnull Path file, BsonDocument document)`  
  _static_
- **method** `void writeSync(@Nonnull Path path, @Nonnull Codec<T> codec, T value, @Nonnull HytaleLogger logger)`
- **method** `void writeToBinaryStream(@Nonnull ByteBuf buf, BsonDocument doc)`  
  _static_
- **method** `byte[] writeToBytes(@Nullable BsonDocument document)`  
  _static_

