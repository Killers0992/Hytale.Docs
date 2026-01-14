# common/util/BitSetUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/BitSetUtil.java`

## Types

### class `BitSetUtil`

```java
public class BitSetUtil
```

#### Fields

- `long[] fromWords`
- `long[] toWords`
- `long WORDS_IN_USE_OFFSET`  
  _final_
- `long WORDS_OFFSET`  
  _final_
- `int wordsInUse`

#### Methods / Constructors

- **ctor** `arraycopy(fromWords, 0, toWords, 0, wordsInUse)`
- **ctor** `catch(NoSuchFieldException e)`
- **ctor** `clear()`
- **method** `void copyValues(@Nonnull BitSet from, @Nonnull BitSet to)`  
  _static_
- **ctor** `copyValuesSlow(from, to)`
- **method** `void copyValuesSlow(@Nonnull BitSet from, @Nonnull BitSet to)`  
  _static_
- **ctor** `getInt(from, WORDS_IN_USE_OFFSET)`
- **ctor** `getObject(from, WORDS_OFFSET)`
- **ctor** `getObject(to, WORDS_OFFSET)`
- **ctor** `if(UnsafeUtil.UNSAFE != null)`
- **ctor** `if(UnsafeUtil.UNSAFE == null)`
- **ctor** `if(wordsInUse > toWords.length)`
- **ctor** `or(from)`
- **ctor** `putInt(to, WORDS_IN_USE_OFFSET, wordsInUse)`
- **ctor** `putObject(to, WORDS_OFFSET, toWords)`
- **ctor** `sneakyThrow(e)`

