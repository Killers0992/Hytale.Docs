# codec/util/RawJsonReader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/util/RawJsonReader.java`

## Types

### class `RawJsonReader`

```java
public class RawJsonReader implements AutoCloseable
```

#### Fields

- `Path backupPath`
- `char[] buffer`  
  _private_
- `char[] buffer`
- `return buffer`
- `char[] buffer`
- `int BUFFER_GROWTH`  
  _final_
- `int bufferIndex`  
  _private_
- `int bufferSize`  
  _private_
- `char c`
- `return c`
- `char c`
- `char c`
- `char c`
- `char c`
- `char c`
- `char c1`
- `return c1`
- `char c2`
- `char c3`
- `char c4`
- `char ch`
- `long charsInBuffer`
- `long charsToSkip`
- `int count`
- `int count`
- `int DEFAULT_CHAR_BUFFER_SIZE`  
  _final_
- `int delta`
- `int digit`
- `int ERROR_LINES_BUFFER`  
  _final_
- `ExtraInfo extraInfo`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean filled`
- `return filled`
- `long haveSkipped`
- `return haveSkipped`
- `Reader in`  
  _private_
- `return index`
- `return index`
- `return index`
- `long l`
- `return l`
- `int line`  
  _private_
- `int lineNumber`
- `int lineStart`  
  _private_
- `int lineStart`
- `int lineStart`
- `int lineStart`
- `int markIndex`  
  _private_
- `int markLine`  
  _private_
- `int markLineStart`  
  _private_
- `long mask`
- `int MIN_CHAR_BUFFER_READ`  
  _final_
- `int n`
- `char[] ncb`
- `int negativeBufferIndex`
- `return negativeBufferIndex`
- `char[] newBuffer`
- `int newSize`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `int offset`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `char read`
- `int read`
- `int read`
- `int read`
- `int read`
- `ThreadLocal<char[]> READ_BUFFER`  
  _final_
- `RawJsonReader reader`
- `StringBuilder s`
- `StringBuilder sb`
- `StringBuilder sb`
- `return search1`
- `return search1`
- `int search1Index`
- `int search1Index`
- `return search2`
- `return search2`
- `return skip`
- `return skip`
- `long skipped`
- `int spaceInBuffer`
- `return start`
- `return start`
- `return start`
- `int start`
- `int streamIndex`  
  _private_
- `String string`
- `return string`
- `StringBuilder tempSb`  
  _private_
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `return true`
- `char u1`
- `char u2`
- `int UNMARKED`  
  _final_
- `long value`
- `return value`
- `return value`
- `long value`
- `long value`
- `return value`
- `long value`
- `return value`
- `T value`
- `return value`
- `T value`
- `return value`

#### Methods / Constructors

- **ctor** `append(read)`
- **ctor** `append('\b')`
- **ctor** `append('\f')`
- **ctor** `append('\n')`
- **ctor** `append('\r')`
- **ctor** `append('\t')`
- **ctor** `append(read)`
- **ctor** `append(read)`
- **ctor** `append(read)`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append('\n')`
- **ctor** `append(" |")`
- **ctor** `append('\n')`
- **ctor** `appendCodePoint(hex)`
- **ctor** `appendLine(s, lineStart, lineNumber)`
- **ctor** `appendLine(s, lineStart, lineNumber)`
- **method** `int appendLine(@Nonnull StringBuilder sb, int index, int lineNumber)`  
  _private_
- **ctor** `appendProblemLine(s, lineStart, this.line)`
- **method** `int appendProblemLine(@Nonnull StringBuilder sb, int index, int lineNumber)`  
  _private_
- **ctor** `arraycopy(this.buffer, this.markIndex, this.buffer, 0, delta)`
- **ctor** `arraycopy(this.buffer, this.markIndex, ncb, 0, delta)`
- **ctor** `captureException(e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(NoSuchFileException e1)`
- **ctor** `catch(IOException e1)`
- **method** `char[] cloneMark()`  
  _public_
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `close()`
- **method** `char[] closeAndTakeBuffer()`  
  _public_
- **ctor** `closeAndTakeBuffer()`
- **method** `void consumeIgnoreCase(@Nonnull String str, int start)`  
  _public_
- **ctor** `consumeIgnoreCase("true", 1)`
- **ctor** `consumeIgnoreCase("false", 1)`
- **ctor** `consumeIgnoreCase("null", 0)`
- **ctor** `consumeIgnoreCase("null", 0)`
- **ctor** `consumeIgnoreCase("true", 0)`
- **ctor** `consumeIgnoreCase("false", 0)`
- **method** `void consumeWhiteSpace()`  
  _public_
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `consumeWhiteSpace()`
- **ctor** `copyOfRange(this.buffer, this.markIndex, this.bufferIndex)`
- **ctor** `decodeJson(reader, extraInfo)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **ctor** `digit(read, 16)`
- **method** `boolean ensure()`  
  _private_
- **method** `return ensure(1)`
- **method** `boolean ensure(int n)`  
  _private_
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure(4)`
- **ctor** `ensure()`
- **ctor** `ensure()`
- **ctor** `ensure(4)`
- **ctor** `ensure(count)`
- **ctor** `ensure(count)`
- **ctor** `ensure(4)`
- **ctor** `ensure()`
- **method** `boolean equalsIgnoreCase(char c1, char c2)`  
  _static_
- **method** `void expect(char expect)`  
  _public_
- **method** `void expect(@Nonnull String str, int start)`  
  _public_
- **ctor** `expect('"')`
- **ctor** `expect('"')`
- **ctor** `expect('{')`
- **ctor** `expect('[')`
- **ctor** `expect('{')`
- **ctor** `expect('[')`
- **ctor** `expect('{')`
- **ctor** `expect('"')`
- **ctor** `expect(':')`
- **ctor** `expect(':')`
- **ctor** `expect('{')`
- **ctor** `expect('"')`
- **ctor** `expect(':')`
- **ctor** `expect(':')`
- **ctor** `expect(':')`
- **ctor** `expect('"')`
- **ctor** `expect(':')`
- **ctor** `expect(':')`
- **ctor** `expect(':')`
- **ctor** `expect('{')`
- **ctor** `expect(':')`
- **ctor** `expect('[')`
- **method** `throw expecting(read, expect)`
- **method** `throw expecting(c, str, start)`
- **method** `throw expecting(read, expect)`
- **method** `throw expecting(c, str, start)`
- **method** `throw expecting(read, "escape char")`
- **method** `throw expecting(read, "escape char")`
- **method** `throw expecting(read, "true' or 'false")`
- **method** `IOException expecting(char read, char expect)`  
  _private_
- **method** `IOException expecting(char read, String expected)`  
  _private_
- **method** `IOException expecting(char read, @Nonnull String expected, int index)`  
  _private_
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "reading string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "reading string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "reading string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "reading string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "skipping string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "skipping string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "skipping string")`
- **method** `throw expectingWhile(read, "HEX Digit 0-F", "skipping string")`
- **method** `IOException expectingWhile(char read, String expected, String reason)`  
  _private_
- **method** `boolean fill()`  
  _private_
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `fill()`
- **ctor** `findLineStart(this.bufferIndex)`
- **ctor** `findLineStart(lineStart)`
- **method** `int findLineStart(int index)`  
  _private_
- **method** `int findOffset(char value)`  
  _public_
- **method** `return findOffset(0, value)`
- **method** `int findOffset(int start, char value)`  
  _public_
- **method** `RawJsonReader fromBuffer(@Nonnull char[] buffer)`  
  _static_
- **method** `return fromJsonString("\"" + str + "\"")`
- **method** `RawJsonReader fromJsonString(@Nonnull String str)`  
  _static_
- **method** `RawJsonReader fromPath(@Nonnull Path path, @Nonnull char[] buffer)`  
  _static_
- **ctor** `fromPath(path, buffer)`
- **method** `RawJsonReader fromRawString(String str)`  
  _static_
- **ctor** `get()`
- **ctor** `get()`
- **method** `char[] getBuffer()`  
  _public_
- **method** `int getBufferIndex()`  
  _public_
- **method** `int getBufferSize()`  
  _public_
- **method** `int getColumn()`  
  _public_
- **method** `int getLine()`  
  _public_
- **ctor** `getLong(this.buffer, offset)`
- **method** `int getMarkDistance()`  
  _public_
- **ctor** `if(this.markIndex <= -1)`
- **ctor** `if(spaceInBuffer > 16384)`
- **ctor** `if(this.markIndex > 16384)`
- **ctor** `if(n > 0)`
- **ctor** `if(this.bufferIndex + n >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(c == '\n')`
- **ctor** `if(skip < 0L)`
- **ctor** `if(skip < negativeBufferIndex)`
- **ctor** `if(charsToSkip <= charsInBuffer)`
- **ctor** `if(this.buffer[this.bufferIndex] == consume)`
- **ctor** `if(consume == '\n')`
- **ctor** `if(c == '\n')`
- **ctor** `if(c == '\n')`
- **ctor** `if(expect == '\n')`
- **ctor** `if(c == '\n')`
- **ctor** `if(read == consume)`
- **ctor** `if(consume == '\n')`
- **ctor** `if(read == expect)`
- **ctor** `if(expect == '\n')`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(c == '\n')`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **ctor** `if(this.bufferIndex >= this.bufferSize)`
- **method** `new IllegalArgumentException("buffer can't be null!")`
- **method** `new IllegalArgumentException("buffer can't be null!")`
- **method** `new IOException("Failed to skip " + n + " char's!")`
- **method** `new IOException("mark can't be used while already marked!")`
- **method** `new IOException("Stream not marked")`
- **method** `new IOException("Unexpected EOF!")`
- **method** `boolean isMarked()`  
  _public_
- **ctor** `log("Failed to load from primary file %s, trying backup file", path)`
- **ctor** `log("Loaded from backup file %s after primary file %s failed to load", backupPath, path)`
- **ctor** `log("Failed to load from both %s and backup file %s", path, backupPath)`
- **ctor** `logOrThrowValidatorExceptions(logger)`
- **method** `void mark(int readAheadLimit)`  
  _public_
- **ctor** `mark()`
- **method** `void mark()`  
  _public_
- **ctor** `mark()`
- **method** `boolean markSupported()`  
  _public_
- **ctor** `parseDouble(this.buffer, start, this.bufferIndex - start)`
- **ctor** `parseDouble(this.buffer, start, this.bufferIndex - start)`
- **ctor** `parseDouble(this.buffer, start, this.bufferIndex - start)`
- **method** `int peek()`  
  _public_
- **method** `return peek(0)`
- **method** `int peek(int n)`  
  _public_
- **ctor** `peek()`
- **ctor** `peek()`
- **method** `boolean peekFor(char consume)`  
  _public_
- **ctor** `println("Reallocate: " + this.buffer.length + " to " + newSize)`
- **method** `public RawJsonReader(@Nonnull char[] preFilledBuffer)`
- **method** `public RawJsonReader(Reader in, @Nonnull char[] buffer)`
- **method** `new RawJsonReader(buffer)`
- **ctor** `read(this.buffer, dst, len)`
- **method** `int read()`  
  _public_
- **method** `boolean readBooleanValue()`  
  _public_
- **ctor** `readBooleanValue()`
- **ctor** `readBooleanValue()`
- **method** `BsonArray readBsonArray(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `readBsonArray0(reader, sb)`
- **ctor** `readBsonArray0(reader, sb)`
- **method** `void readBsonArray0(@Nonnull RawJsonReader reader, @Nonnull StringBuilder sb)`  
  _static_
- **method** `BsonDocument readBsonDocument(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `readBsonDocument0(reader, sb)`
- **method** `void readBsonDocument0(@Nonnull RawJsonReader reader, @Nonnull StringBuilder sb)`  
  _static_
- **ctor** `readBsonDocument0(reader, sb)`
- **method** `BsonValue readBsonValue(@Nonnull RawJsonReader reader)`  
  _static_
- **method** `byte readByteValue()`  
  _public_
- **method** `return readByteValue(10)`
- **method** `byte readByteValue(int radix)`  
  _public_
- **method** `double readDoubleValue()`  
  _public_
- **ctor** `readDoubleValue()`
- **ctor** `readDoubleValue()`
- **ctor** `readDoubleValue()`
- **method** `float readFloatValue()`  
  _public_
- **method** `int readIntValue()`  
  _public_
- **method** `return readIntValue(10)`
- **method** `int readIntValue(int radix)`  
  _public_
- **method** `long readLongValue()`  
  _public_
- **method** `return readLongValue(10)`
- **method** `long readLongValue(int radix)`  
  _public_
- **ctor** `readLongValue(radix)`
- **ctor** `readLongValue(radix)`
- **method** `Void readNullValue()`  
  _public_
- **method** `return readRemainingString()`
- **method** `String readRemainingString()`  
  _public_
- **method** `String readString()`  
  _public_
- **method** `long readStringPartAsLong(int count)`  
  _public_
- **method** `return readStringPartAsLongSlow(count)`
- **method** `long readStringPartAsLongSlow(int count)`  
  _protected_
- **method** `return readStringPartAsLongUnsafe(count)`
- **method** `long readStringPartAsLongUnsafe(int count)`  
  _protected_
- **method** `T readSync(@Nonnull Path path, @Nonnull Codec<T> codec, @Nonnull HytaleLogger logger)`
- **method** `return readSync(path, codec, logger)`
- **ctor** `readSync(backupPath, codec, logger)`
- **method** `T readSyncWithBak(@Nonnull Path path, @Nonnull Codec<T> codec, @Nonnull HytaleLogger logger)`
- **method** `boolean ready()`  
  _public_
- **method** `void reset()`  
  _public_
- **ctor** `reset()`
- **ctor** `return(this.markIndex >= 0)`
- **ctor** `return(this.buffer[this.bufferIndex] == consume)`
- **method** `boolean seekToKey(@Nonnull RawJsonReader reader, @Nonnull String search)`  
  _static_
- **method** `String seekToKeyFromObjectContinued(@Nonnull RawJsonReader reader, @Nonnull String search1, @Nonnull String search2)`  
  _static_
- **method** `String seekToKeyFromObjectStart(@Nonnull RawJsonReader reader, @Nonnull String search1, @Nonnull String search2)`  
  _static_
- **ctor** `set(newBuffer)`
- **ctor** `setLength(0)`
- **ctor** `setLength(0)`
- **ctor** `setLength(0)`
- **ctor** `setLength(0)`
- **method** `long skip(long skip)`  
  _public_
- **ctor** `skip(n)`
- **method** `void skipArray()`  
  _public_
- **ctor** `skipArray()`
- **ctor** `skipArrayContinued()`
- **method** `void skipArrayContinued()`  
  _public_
- **method** `void skipBooleanValue()`  
  _public_
- **method** `void skipDoubleValue()`  
  _public_
- **ctor** `skipDoubleValue()`
- **ctor** `skipDoubleValue()`
- **ctor** `skipDoubleValue()`
- **method** `void skipFloatValue()`  
  _public_
- **method** `void skipIntValue()`  
  _public_
- **method** `void skipIntValue(int radix)`  
  _public_
- **method** `void skipLongValue()`  
  _public_
- **ctor** `skipLongValue(10)`
- **method** `void skipLongValue(int radix)`  
  _public_
- **ctor** `skipLongValue()`
- **ctor** `skipLongValue(radix)`
- **method** `void skipNullValue()`  
  _public_
- **ctor** `skipNullValue()`
- **ctor** `skipNullValue()`
- **ctor** `skipNullValue()`
- **method** `void skipObject()`  
  _public_
- **ctor** `skipObject()`
- **ctor** `skipObjectContinued()`
- **method** `void skipObjectContinued()`  
  _public_
- **method** `void skipOrThrow(long n)`  
  _public_
- **ctor** `skipRemainingString()`
- **method** `void skipRemainingString()`  
  _public_
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **method** `void skipString()`  
  _public_
- **ctor** `skipString()`
- **ctor** `skipString()`
- **ctor** `skipString()`
- **method** `void skipValue()`  
  _public_
- **ctor** `skipValue()`
- **ctor** `skipValue()`
- **ctor** `skipValue()`
- **method** `new StringBuilder(1024)`
- **method** `new StringBuilder(1024)`
- **method** `new StringBuilder("{")`
- **method** `new StringBuilder("[")`
- **ctor** `switch(ch)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `switch(read)`
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `toUpperCase(c1)`
- **ctor** `toUpperCase(c2)`
- **method** `boolean tryConsume(char consume)`  
  _public_
- **method** `boolean tryConsume(@Nonnull String str)`  
  _public_
- **method** `return tryConsume(str, 0)`
- **method** `boolean tryConsume(@Nonnull String str, int start)`  
  _public_
- **method** `boolean tryConsumeOrExpect(char consume, char expect)`  
  _public_
- **method** `int tryConsumeSome(@Nonnull String str, int start)`  
  _public_
- **ctor** `tryConsumeSome(search1, 0)`
- **ctor** `tryConsumeSome(search1, 0)`
- **method** `boolean tryConsumeString(@Nonnull String str)`  
  _public_
- **method** `throw unexpectedChar(read)`
- **method** `throw unexpectedChar(read)`
- **method** `throw unexpectedChar(read)`
- **method** `IOException unexpectedChar(char read)`  
  _private_
- **method** `throw unexpectedEOF()`
- **method** `IOException unexpectedEOF()`  
  _private_
- **ctor** `unexpectedEOF()`
- **ctor** `unexpectedEOF()`
- **ctor** `unexpectedEOF()`
- **ctor** `unexpectedEOF()`
- **method** `void unmark()`  
  _public_
- **ctor** `unmark()`
- **method** `void validateBsonArray(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `validateBsonArray(reader)`
- **method** `void validateBsonDocument(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `validateBsonDocument(reader)`
- **ctor** `validateBsonValue(reader)`
- **ctor** `validateBsonValue(reader)`
- **method** `void validateBsonValue(@Nonnull RawJsonReader reader)`  
  _static_
- **ctor** `while(this.bufferIndex + n > this.bufferSize)`
- **ctor** `while(haveSkipped < skip)`
- **ctor** `while(true)`
- **ctor** `while(true)`
- **ctor** `while(this.bufferIndex < this.bufferSize)`
- **ctor** `while(true)`
- **ctor** `while(this.bufferIndex < this.bufferSize)`
- **ctor** `while(true)`
- **ctor** `while(this.bufferIndex < this.bufferSize)`
- **ctor** `while(true)`
- **ctor** `while(this.bufferIndex < this.bufferSize)`
- **ctor** `while(true)`
- **ctor** `while(this.bufferIndex < this.bufferSize)`
- **ctor** `while(lineStart > 0 && lineNumber > this.line - 10)`
- **ctor** `while(lineNumber < this.line)`
- **ctor** `while(lineStart < this.bufferSize && lineNumber < this.line + 10)`
- **ctor** `while(index > 0 && this.buffer[index] != '\n')`
- **ctor** `while(index < this.bufferSize && this.buffer[index] != '\n')`
- **ctor** `while(index < this.bufferSize && this.buffer[index] != '\n')`
- **ctor** `while(true)`
- **ctor** `while(true)`
- **ctor** `while(true)`
- **ctor** `while(true)`
- **ctor** `while(true)`

