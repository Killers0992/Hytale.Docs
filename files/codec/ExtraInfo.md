# codec/ExtraInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/ExtraInfo.java`

## Types

### class `ExtraInfo`

```java
public class ExtraInfo
```

#### Fields

- `CodecStore codecStore`  
  _final_
- `int[] columnNumbers`  
  _private_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String GENERATED_ID_PREFIX`  
  _final_
- `int i`
- `String ignoredUnknownKey`
- `String[] ignoredUnknownKeys`  
  _private_
- `int ignoredUnknownSize`  
  _private_
- `int index`
- `return index`
- `int index`
- `int index`
- `int index`
- `int index`
- `int index`
- `return index`
- `int index`
- `int[] intKeys`  
  _private_
- `String key`
- `int keysInitialSize`  
  _final_
- `int keysSize`  
  _private_
- `int lastIndex`
- `int lastIndex`
- `int legacyVersion`  
  _final_
- `int[] lineNumbers`  
  _private_
- `Object> metadata`
- `int newLength`
- `StringBuilder sb`
- `String str`
- `return str`
- `String str`
- `String[] stringKeys`  
  _private_
- `ThreadLocal<ExtraInfo> THREAD_LOCAL`  
  _final_
- `return true`
- `return true`
- `List<String> unknownKeys`  
  _final_
- `int UNSET_VERSION`  
  _final_
- `ValidationResults validationResults`  
  _final_

#### Methods / Constructors

- **ctor** `add(key)`
- **ctor** `add(key)`
- **method** `void addUnknownKey(@Nonnull String key)`  
  _public_
- **ctor** `append(separator)`
- **ctor** `append(str)`
- **ctor** `append(this.intKeys[i])`
- **ctor** `append("ExtraInfo\n")`
- **method** `void appendDetailsTo(@Nonnull StringBuilder sb)`  
  _public_
- **ctor** `apply(this)`
- **method** `boolean consumeIgnoredUnknownKey(@Nonnull RawJsonReader reader)`  
  _public_
- **method** `boolean consumeIgnoredUnknownKey(@Nonnull String key)`  
  _public_
- **ctor** `copyOf(this.stringKeys, newLength)`
- **ctor** `copyOf(this.intKeys, newLength)`
- **ctor** `copyOf(this.lineNumbers, newLength)`
- **ctor** `copyOf(this.columnNumbers, newLength)`
- **method** `public ExtraInfo()`
- **method** `public ExtraInfo(int version)`
- **method** `public ExtraInfo(int version, @Nonnull Function<ExtraInfo, ValidationResults> validationResultsSupplier)`
- **ctor** `for(int i = 0; i < this.keysSize; i++)`
- **method** `CodecStore getCodecStore()`  
  _public_
- **ctor** `getColumn()`
- **ctor** `getColumn()`
- **method** `int getKeysSize()`  
  _public_
- **method** `int getLegacyVersion()`  
  _public_
- **ctor** `getLine()`
- **ctor** `getLine()`
- **method** `Object> getMetadata()`
- **method** `List<String> getUnknownKeys()`  
  _public_
- **method** `ValidationResults getValidationResults()`  
  _public_
- **method** `int getVersion()`  
  _public_
- **ctor** `grow(index)`
- **method** `int grow(int oldSize)`  
  _static_
- **ctor** `if(this.stringKeys.length <= index)`
- **ctor** `if(this.ignoredUnknownKeys.length <= index)`
- **ctor** `if(this.keysSize == 0)`
- **ctor** `if(this.keysSize == 0)`
- **ctor** `if(this.keysSize == 1)`
- **ctor** `if(str != null)`
- **method** `void ignoreUnusedKey(String key)`  
  _public_
- **method** `int nextIgnoredUnknownIndex()`  
  _private_
- **ctor** `nextIgnoredUnknownIndex()`
- **method** `int nextKeyIndex()`  
  _private_
- **ctor** `nextKeyIndex()`
- **ctor** `nextKeyIndex()`
- **ctor** `nextKeyIndex()`
- **ctor** `nextKeyIndex()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `int peekColumn()`  
  _public_
- **method** `String peekKey()`  
  _public_
- **method** `return peekKey('.')`
- **method** `String peekKey(char separator)`  
  _public_
- **method** `int peekLine()`  
  _public_
- **method** `void popIgnoredUnusedKey()`  
  _public_
- **method** `void popKey()`  
  _public_
- **method** `void pushIntKey(int key)`  
  _public_
- **method** `void pushIntKey(int key, RawJsonReader reader)`  
  _public_
- **method** `void pushKey(String key)`  
  _public_
- **method** `void pushKey(String key, RawJsonReader reader)`  
  _public_
- **ctor** `readString()`
- **method** `void readUnknownKey(@Nonnull RawJsonReader reader)`  
  _public_
- **method** `new StringBuilder()`
- **ctor** `switch(key)`
- **method** `new ThrowingValidationResults(this)`
- **method** `new ThrowingValidationResults(this)`
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `valueOf(this.intKeys[0])`
- **ctor** `withInitial(ExtraInfo::new)`

