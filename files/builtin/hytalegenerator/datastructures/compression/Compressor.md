# builtin/hytalegenerator/datastructures/compression/Compressor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/datastructures/compression/Compressor.java`

## Types

### class `Compressor`

```java
public class Compressor
```

#### Fields

- `Object[] ca`
- `int caIndex`
- `int currentRun`
- `Object[] data`  
  _final_
- `int i`
- `int initialLength`  
  _final_
- `int length`
- `int MIN_RUN`  
  _final_
- `Object obj`
- `Object[] out`
- `int outIndex`
- `Object[] result`
- `int resultIndex`
- `Run run`
- `int runIndex`
- `Object runObj`
- `Object[] trimmedResult`

#### Methods / Constructors

- **ctor** `arraycopy(result, 0, trimmedResult, 0, trimmedResult.length)`
- **method** `private CompressedArray(Object[] data, int initialLength)`
- **method** `CompressedArray<T> compressOnReference(@Nonnull T[] in)`
- **method** `T[] decompress(@Nonnull CompressedArray<T> compressedArray)`
- **ctor** `for(int i = 0; i < result.length; i++)`
- **ctor** `for(; caIndex < ca.length; caIndex++)`
- **ctor** `for(runIndex = 0; runIndex < run.length; runIndex++)`
- **ctor** `if(in[i] != runObj && currentRun >= 7)`
- **method** `else if(in[i] != runObj && currentRun < 7)`
- **ctor** `if(currentRun >= 7)`
- **ctor** `if(ca[caIndex] instanceof Run)`
- **method** `new Run(runObj, currentRun)`
- **method** `new Run(runObj, currentRun)`
- **method** `private Run(Object obj, int length)`
- **ctor** `while(currentRun > 0)`
- **ctor** `while(currentRun > 0)`

### class `Run`

```java
static class Run
```

#### Fields

- `int length`
- `Object obj`

#### Methods / Constructors

- **method** `private Run(Object obj, int length)`

### class `CompressedArray`

```java
static class CompressedArray
```

#### Fields

- `Object[] data`  
  _final_
- `int initialLength`  
  _final_

#### Methods / Constructors

- **method** `private CompressedArray(Object[] data, int initialLength)`

