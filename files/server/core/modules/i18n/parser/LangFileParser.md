# server/core/modules/i18n/parser/LangFileParser.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/i18n/parser/LangFileParser.java`

## Types

### class `LangFileParser`

```java
public class LangFileParser
```

#### Fields

- `boolean bool`
- `String currKey`
- `StringBuilder currValue`
- `int eqIdx`
- `String existing`
- `String existing`
- `boolean isMultiline`
- `String key`
- `String line`
- `int lineNumber`
- `String literal`
- `return literal`
- `String> translations`
- `return translations`
- `String value`
- `String valueLine`

#### Methods / Constructors

- **method** `String escape(@Nonnull StringBuilder builder)`  
  _static_
- **ctor** `if(currKey == null)`
- **ctor** `if(bool)`
- **ctor** `if(existing != null)`
- **ctor** `if(!isMultiline)`
- **ctor** `if(existing != null)`
- **ctor** `if(currKey != null)`
- **ctor** `indexOf('=')`
- **method** `String literal(@Nonnull String value)`  
  _static_
- **method** `String> parse(@Nonnull BufferedReader reader)`
- **ctor** `replace("\\t", "\t")`
- **method** `new StringBuilder()`
- **ctor** `TranslationParseException(String message, int lineNumber, String lineContent)`
- **method** `new TranslationParseException("Missing '=' in key-value line", lineNumber, line)`
- **method** `new TranslationParseException("Empty key in line", lineNumber, line)`
- **method** `new TranslationParseException("Empty value in line", lineNumber, line)`
- **method** `new TranslationParseException("Duplicate key in line", lineNumber, line)`
- **method** `new TranslationParseException("Duplicate key in line", lineNumber, line)`
- **method** `new TranslationParseException("Unexpected end of key-value line", lineNumber, currKey)`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`

### class `TranslationParseException`

```java
static class TranslationParseException extends Exception
```

#### Methods / Constructors

- **ctor** `TranslationParseException(String message, int lineNumber, String lineContent)`

