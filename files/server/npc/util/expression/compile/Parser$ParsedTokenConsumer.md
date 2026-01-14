# server/npc/util/expression/compile/Parser$ParsedTokenConsumer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/expression/compile/Parser$ParsedTokenConsumer.java`
- **Package:** `com.hypixel.hytale.server.npc.util.expression.compile`

## Imports

- `java.text.ParseException`

## Types

### interface `ParsedTokenConsumer`

```java
public interface ParsedTokenConsumer
```

#### Fields

- `throws ParseException`
- `throws ParseException`

#### Methods / Constructors

- **method** `void done()`
- **method** `void processFunction(int paramInt)`
- **method** `void processOperator(Parser.ParsedToken paramParsedToken)`
- **method** `void processTuple(Parser.ParsedToken paramParsedToken, int paramInt)`
- **method** `void pushOperand(Parser.ParsedToken paramParsedToken)`

