# common/util/ArrayUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/ArrayUtil.java`

## Types

### class `ArrayUtil`

```java
public class ArrayUtil
```

#### Fields

- `int a`
- `byte a`
- `return a1`
- `return a2`
- `T[]> aClass`
- `T[] arrayOfT`
- `return arrayOfT`
- `BitSet[] EMPTY_BITSET_ARRAY`  
  _final_
- `boolean[] EMPTY_BOOLEAN_ARRAY`  
  _final_
- `byte[] EMPTY_BYTE_ARRAY`  
  _final_
- `double[] EMPTY_DOUBLE_ARRAY`  
  _final_
- `Map.Entry[] EMPTY_ENTRY_ARRAY`  
  _final_
- `float[] EMPTY_FLOAT_ARRAY`  
  _final_
- `int[] EMPTY_INT_ARRAY`  
  _final_
- `Integer[] EMPTY_INTEGER_ARRAY`  
  _final_
- `long[] EMPTY_LONG_ARRAY`  
  _final_
- `Object[] EMPTY_OBJECT_ARRAY`  
  _final_
- `String[] EMPTY_STRING_ARRAY`  
  _final_
- `Supplier[] EMPTY_SUPPLIER_ARRAY`  
  _final_
- `< end`
- `< end`
- `EndType[] endArray`
- `return endArray`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `> from`
- `> from`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `return i`
- `int i`
- `return i`
- `int index`
- `int index`
- `int length`
- `< length`
- `T[] newArray`
- `return newArray`
- `T[] newArray`
- `return newArray`
- `T[] newArray`
- `return newArray`
- `int newLength`
- `return null`
- `T o1`
- `T o2`
- `T[][] ret`
- `return ret`
- `byte[][] ret`
- `return ret`
- `int start`
- `int start`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `T[] append(@Nullable T[] arr, @Nonnull T t)`
- **ctor** `apply(array.length)`
- **ctor** `apply(array[i])`
- **ctor** `arraycopy(a2, 0, newArray, a1.length, a2.length)`
- **ctor** `arraycopy(arr, 0, newArray, 0, index)`
- **ctor** `arraycopy(arr, index + 1, newArray, index, newLength - index)`
- **ctor** `checkFromToIndex(from, to, ar.length)`
- **ctor** `checkFromToIndex(from, to, ar.length)`
- **method** `T[] combine(@Nullable T[] a1, @Nullable T[] a2)`
- **method** `boolean contains(@Nonnull T[] array, @Nullable T obj)`
- **method** `boolean contains(@Nonnull T[] array, @Nullable T obj, int start, int end)`
- **method** `EndType[] copyAndMutate(@Nullable StartType[] array, @Nonnull Function<StartType, EndType> adapter, @Nonnull IntFunction<EndType[]> arrayProvider)`
- **ctor** `copyOf(a1, a1.length + a2.length)`
- **ctor** `copyOf(arr, arr.length + 1)`
- **method** `T[] emptyArray()`
- **method** `V>[] emptyEntryArray()`
- **method** `Supplier<T>[] emptySupplierArray()`
- **method** `boolean equals(@Nullable T[] a, @Nullable T[] a2, @Nonnull UnaryBiPredicate<T> predicate)`
- **ctor** `for(int i = 0; i < endArray.length; i++)`
- **ctor** `for(int i = 0; i < start.length; i++)`
- **ctor** `for(int i = 0; i < length;)`
- **ctor** `for(int i = 0; i < ret.length; i++)`
- **ctor** `for(int i = 0; i < ret.length; i++)`
- **ctor** `for(int i = to - 1; i > from; i--)`
- **ctor** `for(int i = to - 1; i > from; i--)`
- **ctor** `for(int i = start; i < end; i++)`
- **ctor** `for(int i = start; i < end; i++)`
- **ctor** `getClass()`
- **method** `int grow(int oldSize)`  
  _static_
- **ctor** `if(arr == null)`
- **ctor** `if(array[i] != start[i])`
- **ctor** `if(a == a2)`
- **ctor** `if(a == null || a2 == null)`
- **ctor** `if(a2.length != length)`
- **ctor** `if(obj == null)`
- **method** `int indexOf(@Nonnull T[] array, @Nullable T obj)`
- **method** `return indexOf(array, obj, 0, array.length)`
- **method** `int indexOf(@Nonnull T[] array, @Nullable T obj, int start, int end)`
- **method** `T[] remove(@Nonnull T[] arr, int index)`
- **method** `void shuffleArray(@Nonnull int[] ar, int from, int to, @Nonnull Random rnd)`  
  _static_
- **method** `void shuffleArray(@Nonnull byte[] ar, int from, int to, @Nonnull Random rnd)`  
  _static_
- **method** `T[][] split(@Nonnull T[] data, int size)`
- **method** `byte[][] split(@Nonnull byte[] data, int size)`  
  _static_
- **method** `boolean startsWith(@Nonnull byte[] array, @Nonnull byte[] start)`  
  _static_

