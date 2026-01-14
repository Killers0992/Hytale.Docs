# builtin/hytalegenerator/ArrayUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/ArrayUtil.java`

## Types

### class `ArrayUtil`

```java
public class ArrayUtil
```

#### Fields

- `int baseSize`
- `int BINARY_SIZE_THRESHOLD`
- `int comparison`
- `T[] copy`
- `return copy`
- `int elementIndex`
- `T[] expanded`
- `return expanded`
- `int i`
- `int i`
- `int i`
- `int i`
- `return i`
- `int index`
- `return index`
- `T item`
- `int listSize`
- `< listSize`
- `int max`
- `int min`
- `List<List<T>> out`
- `return out`
- `return out`
- `< partCount`
- `< partCount`
- `< partCount`
- `int partIndex`
- `List<T> partList`
- `int partSize`
- `< partSize`
- `int[] partSizes`
- `int remainder`
- `int[] sizes`
- `return sizes`

#### Methods / Constructors

- **ctor** `add(partList)`
- **method** `T[] append(@Nonnull T[] a, T e)`
- **ctor** `arraycopy(a, 0, copy, 0, a.length)`
- **ctor** `arraycopy(source, 0, destination, 0, source.length)`
- **ctor** `arraycopy(a, 0, expanded, 0, a.length)`
- **method** `return binarySearch(sortedList, gauge, comparator)`
- **method** `int binarySearch(@Nonnull List<T> sortedList, @Nonnull G gauge, @Nonnull BiFunction<G, T, Integer> comparator)`
- **method** `T[] brokenCopyOf(@Nonnull T[] a)`
- **method** `void copy(@Nonnull T[] source, @Nonnull T[] destination)`
- **ctor** `for(i = 0; i < listSize; i++)`
- **ctor** `for(i = listSize; i < partCount; i++)`
- **ctor** `for(int partIndex = 0; partIndex < partCount; partIndex++)`
- **ctor** `for(int i = 0; i < partSize; i++)`
- **ctor** `for(int i = 0; i < partCount; i++)`
- **ctor** `for(int i = 0; i < sortedList.size()`
- **ctor** `get(index)`
- **ctor** `getPartSizes(listSize, partCount)`
- **method** `int[] getPartSizes(int total, int partCount)`  
  _static_
- **ctor** `if(partCount < 1)`
- **ctor** `if(partCount == 1)`
- **ctor** `if(listSize <= partCount)`
- **ctor** `if(total < 0 || partCount < 1)`
- **ctor** `if(total == 0)`
- **ctor** `if(i < remainder)`
- **ctor** `if(comparison == 0)`
- **ctor** `if(min == max - 1)`
- **ctor** `if(comparison == -1)`
- **method** `new IllegalArgumentException("arrays must have the same size")`
- **method** `new IllegalArgumentException("parts must be greater than 0")`
- **method** `new IllegalArgumentException("total and/or parts must be greater than 0")`
- **ctor** `intValue()`
- **ctor** `singletonList(list)`
- **ctor** `size()`
- **ctor** `size()`
- **method** `int sortedSearch(@Nonnull List<T> sortedList, @Nonnull G gauge, @Nonnull BiFunction<G, T, Integer> comparator)`
- **method** `List<List<T>> split(@Nonnull List<T> list, int partCount)`
- **ctor** `while(true)`

