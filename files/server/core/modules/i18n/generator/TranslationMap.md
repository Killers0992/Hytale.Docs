# server/core/modules/i18n/generator/TranslationMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/i18n/generator/TranslationMap.java`

## Types

### class `TranslationMap`

```java
public class TranslationMap
```

#### Fields

- `Comparator<String> comparator`
- `int firstDotIndex`
- `String key`
- `String> map`
- `ObjectArrayList<String> objectArrayList`
- `String otherValue`
- `String> sorted`

#### Methods / Constructors

- **method** `String> asMap()`
- **ctor** `comparing(fullKey -> { int firstDotIndex = fullKey.indexOf('.')`
- **ctor** `for(String key : objectArrayList)`
- **method** `String get(String key)`  
  _public_
- **ctor** `get(key)`
- **ctor** `getKey()`
- **ctor** `getValue()`
- **method** `void put(String key, String value)`  
  _public_
- **ctor** `put(key, value)`
- **method** `void putAbsentKeys(@Nonnull TranslationMap other)`  
  _public_
- **ctor** `putAll(initial)`
- **ctor** `putIfAbsent(key, otherValue)`
- **ctor** `removeAll(keys)`
- **method** `void removeKeys(@Nonnull Collection<? extends String> keys)`  
  _public_
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **ctor** `sort(comparator)`
- **method** `void sortByKeyBeforeFirstDot()`  
  _public_
- **ctor** `substring(0, firstDotIndex)`
- **ctor** `substring(firstDotIndex + 1)`
- **ctor** `thenComparing(fullKey -> { /* */ int firstDotIndex = fullKey.indexOf('.')`
- **method** `public TranslationMap(Map<String, String> initial)`
- **method** `public TranslationMap(@Nonnull Properties initial)`
- **method** `public TranslationMap()`
- **ctor** `unmodifiableMap(this.map)`

