# server/core/universe/world/chunk/environment/EnvironmentColumn.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/environment/EnvironmentColumn.java`

## Types

### class `EnvironmentColumn`

```java
public class EnvironmentColumn
```

#### Fields

- `int currentValue`
- `return false`
- `return false`
- `int i`
- `return i`
- `int i`
- `int i`
- `int i`
- `int idx`
- `int idx`
- `int idx`
- `int keys`
- `int keys`
- `int l`
- `int max`
- `int max`
- `return max`
- `int max`
- `int MAX`  
  _final_
- `IntArrayList maxYs`  
  _final_
- `int mid`
- `int min`
- `int min`
- `return min`
- `int min`
- `int MIN`  
  _final_
- `int n`
- `int n`
- `< n`
- `int n`
- `< n`
- `int n`
- `< n`
- `int r`
- `int result`
- `return result`
- `EnvironmentColumn that`
- `return true`
- `IntArrayList values`  
  _final_
- `int y`

#### Methods / Constructors

- **ctor** `add(value)`
- **ctor** `add(idx, y)`
- **ctor** `add(idx, value)`
- **ctor** `add(idx, y - 1)`
- **ctor** `add(idx + 1, value)`
- **ctor** `add(idx + 1, y)`
- **ctor** `add(idx + 1, value)`
- **ctor** `add(idx, y)`
- **ctor** `add(idx, value)`
- **ctor** `add(idx, y - 1)`
- **ctor** `add(idx, currentValue)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void copyFrom(@Nonnull EnvironmentColumn other)`  
  _public_
- **method** `void deserialize(@Nonnull ByteBuf buf, @Nonnull ToIntFunction<ByteBuf> valueDeserializer)`  
  _public_
- **ctor** `ensureCapacity(n)`
- **ctor** `ensureCapacity(n + 1)`
- **method** `public EnvironmentColumn(@Nonnull int[] maxYs, @Nonnull int[] values)`
- **method** `public EnvironmentColumn(@Nonnull IntArrayList maxYs, @Nonnull IntArrayList values)`
- **method** `public EnvironmentColumn(int initialId)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int y = fromY; y <= toY; y++)`
- **ctor** `for(i = 0; i < n; i++)`
- **ctor** `for(i = 0; i <= n; i++)`
- **ctor** `for(int i = 0; i < n; i++)`
- **ctor** `for(i = 0; i < n; i++)`
- **ctor** `for(i = 0; i <= n; i++)`
- **method** `int get(int y)`  
  _public_
- **ctor** `getInt(index)`
- **ctor** `getInt(index)`
- **ctor** `getInt(idx)`
- **ctor** `getInt(idx)`
- **ctor** `getInt(idx)`
- **ctor** `getInt(i)`
- **method** `int getMax(int y)`  
  _public_
- **method** `int getMin(int y)`  
  _public_
- **method** `int getValue(int index)`  
  _public_
- **method** `int getValueMax(int index)`  
  _public_
- **method** `int getValueMin(int index)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(currentValue == value)`
- **ctor** `if(idx < keys)`
- **ctor** `if(idx > 0)`
- **ctor** `if(min == max)`
- **method** `else if(min == y)`
- **method** `else if(max == y)`
- **ctor** `if(idx == keys)`
- **ctor** `if(idx > 0)`
- **ctor** `if(idx < keys)`
- **method** `new IllegalStateException("maxY + 1 != values")`
- **method** `int indexOf(int y)`  
  _public_
- **ctor** `indexOf(y)`
- **ctor** `indexOf(y)`
- **ctor** `indexOf(y)`
- **method** `int maxys_size()`
- **ctor** `readInt()`
- **ctor** `removeInt(idx)`
- **ctor** `removeInt(idx)`
- **ctor** `removeInt(idx - 1)`
- **ctor** `removeInt(idx - 1)`
- **method** `void serialize(@Nonnull ByteBuf buf, @Nonnull IntObjectConsumer<ByteBuf> valueSerializer)`  
  _public_
- **method** `void serializeProtocol(@Nonnull ByteBuf buf)`  
  _public_
- **method** `void set(int value)`  
  _public_
- **method** `void set(int y, int value)`  
  _public_
- **ctor** `set(idx, value)`
- **ctor** `set(idx - 1, y)`
- **ctor** `set(idx, y - 1)`
- **method** `void set(int fromY, int toY, int value)`  
  _public_
- **ctor** `set(y, value)`
- **ctor** `size()`
- **method** `int size()`  
  _public_
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **method** `String toString()`  
  _public_
- **method** `void trim()`  
  _public_
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `while(l <= r)`
- **ctor** `writeInt(n)`
- **ctor** `writeShortLE(n + 1)`
- **ctor** `writeShortLE(min)`
- **ctor** `writeShortLE(min)`

