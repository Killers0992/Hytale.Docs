# codec/builder/StringTreeMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/builder/StringTreeMap.java`

## Types

### class `StringTreeMap`

```java
public class StringTreeMap
```

#### Fields

- `char c1`
- `return c1`
- `char c2`
- `char c3`
- `char c4`
- `return def`
- `return def`
- `return def`
- `return def`
- `return def`
- `int end`
- `int end`
- `Long2ObjectMap.Entry<StringTreeMap<V>> entry`
- `StringTreeMap<V> entry`
- `StringTreeMap<V> entry`
- `return entry`
- `return entry`
- `String key`  
  _private_
- `int keyLength`
- `int length`
- `Long2ObjectMap<StringTreeMap<V>> map`  
  _private_
- `int newEnd`
- `int newStart`
- `ObjectIterator<Long2ObjectMap.Entry<StringTreeMap<V>>> objectIterator`
- `V oldFields`
- `V oldFields`
- `String oldKey`
- `String oldKey`
- `long part`
- `long part`
- `long part`
- `int STRING_PART_SIZE`  
  _final_
- `V value`  
  _private_
- `long value`
- `return value`
- `return value`

#### Methods / Constructors

- **ctor** `charAt(start)`
- **ctor** `charAt(start + 1)`
- **ctor** `charAt(start + 2)`
- **ctor** `charAt(start + 3)`
- **method** `return consumeEntryKey(reader, def, end, this)`
- **method** `return consumeEntryKey(reader, def, newEnd, entry)`
- **method** `StringTreeMap<V> consumeEntryKey(@Nonnull RawJsonReader reader, StringTreeMap<V> def, int end, @Nonnull StringTreeMap<V> entry)`  
  _private_
- **ctor** `expect('"')`
- **ctor** `expect('"')`
- **ctor** `expect('"')`
- **ctor** `expect('"')`
- **method** `StringTreeMap<V> findEntry(@Nonnull RawJsonReader reader)`  
  _public_
- **method** `return findEntry0(reader, null, end)`
- **method** `return findEntry0(reader, def, end)`
- **method** `StringTreeMap<V> findEntry0(@Nonnull RawJsonReader reader, StringTreeMap<V> def, int end)`  
  _protected_
- **ctor** `findEntry0(reader, def, newEnd)`
- **method** `StringTreeMap<V> findEntryOrDefault(@Nonnull RawJsonReader reader, StringTreeMap<V> def)`  
  _public_
- **ctor** `findOffset('"')`
- **ctor** `findOffset('"')`
- **ctor** `get(part)`
- **ctor** `get(part)`
- **method** `String getKey()`  
  _public_
- **method** `V getValue()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(parent.map != null)`
- **ctor** `if(start >= end)`
- **ctor** `if(this.map == null)`
- **ctor** `if(newStart >= end)`
- **ctor** `if(entry.map == null)`
- **ctor** `if(this.map == null)`
- **ctor** `if(this.key == null)`
- **ctor** `if(entry == null)`
- **ctor** `if(newEnd != 0)`
- **ctor** `if(newEnd == 0)`
- **ctor** `if(entry.map == null)`
- **ctor** `if(keyLength < end)`
- **method** `new IllegalStateException("Keys don't match: " + this.key + " != " + key)`
- **method** `new IllegalStateException("Incorrectly built tree!")`
- **method** `new IllegalStateException("Incorrectly built tree!")`
- **ctor** `iterator()`
- **ctor** `length()`
- **method** `new Long2ObjectOpenHashMap()`
- **ctor** `max(end - 4, 0)`
- **ctor** `next()`
- **method** `void put(@Nonnull String key, V values)`  
  _public_
- **method** `void put0(@Nonnull String key, V fields, int start, int end)`  
  _private_
- **ctor** `put0(key, fields, start + 4, end)`
- **ctor** `putAll(entries)`
- **method** `void putAll(@Nonnull Map<String, V> entries)`  
  _public_
- **ctor** `readStringPartAsLong(key, start, end)`
- **ctor** `readStringPartAsLong(key, start, end)`
- **method** `long readStringPartAsLong(@Nonnull String key, int start, int end)`  
  _static_
- **method** `void remove(@Nonnull String key)`  
  _public_
- **ctor** `remove(part)`
- **ctor** `remove(part)`
- **method** `void remove0(@Nonnull String key, int start, int end)`  
  _protected_
- **ctor** `remove0(key, newStart, end)`
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **ctor** `skipRemainingString()`
- **method** `public StringTreeMap()`
- **method** `public StringTreeMap(@Nonnull StringTreeMap<V> parent)`
- **method** `public StringTreeMap(@Nonnull Map<String, V> entries)`
- **method** `String toString()`  
  _public_

