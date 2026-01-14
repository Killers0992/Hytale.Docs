# logger/util/LoggerPrintStream.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/logger/util/LoggerPrintStream.java`

## Types

### class `LoggerPrintStream`

```java
public class LoggerPrintStream extends PrintStream /* */
```

#### Fields

- `ByteArrayOutputStream bufferedOutput`  
  _final_
- `int i`
- `int last`  
  _private_
- `< len`
- `Level level`  
  _final_
- `HytaleLogger logger`  
  _final_

#### Methods / Constructors

- **method** `new ArrayIndexOutOfBoundsException(len)`
- **ctor** `for(int i = 0; i < len; i++)`
- **method** `Level getLevel()`  
  _public_
- **method** `HytaleLogger getLogger()`  
  _public_
- **ctor** `if(this.last == 13 && b == 10)`
- **ctor** `if(b != 10 && b != 13)`
- **ctor** `if(len < 0)`
- **method** `public LoggerPrintStream(HytaleLogger logger, Level level)`
- **ctor** `reset()`
- **method** `void write(int b)`  
  _public_
- **ctor** `write(b)`
- **method** `void write(byte[] buf, int off, int len)`  
  _public_
- **ctor** `write(buf[off + i])`

