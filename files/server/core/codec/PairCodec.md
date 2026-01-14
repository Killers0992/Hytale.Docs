# server/core/codec/PairCodec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/codec/PairCodec.java`

## Types

### class `PairCodec`

```java
public class PairCodec
```

#### Fields

- `BuilderCodec<IntegerPair> CODEC`  
  _final_
- `BuilderCodec<IntegerStringPair> CODEC`  
  _final_
- `Integer left`  
  _private_
- `Integer left`  
  _private_
- `Integer right`  
  _private_
- `String right`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `IntegerPair fromPair(@Nonnull Pair<Integer, Integer> pair)`  
  _static_
- **method** `IntegerStringPair fromPair(@Nonnull Pair<Integer, String> pair)`  
  _static_
- **method** `Integer getLeft()`  
  _public_
- **method** `Integer getLeft()`  
  _public_
- **method** `Integer getRight()`  
  _public_
- **method** `String getRight()`  
  _public_
- **method** `public IntegerPair()`
- **method** `public IntegerPair(Integer left, Integer right)`
- **method** `public IntegerStringPair()`
- **method** `public IntegerStringPair(Integer left, String right)`
- **ctor** `of(this.left, this.right)`
- **ctor** `of(this.left, this.right)`
- **method** `Integer> toPair()`
- **method** `String> toPair()`

### class `IntegerPair`

```java
static class IntegerPair
```

#### Fields

- `BuilderCodec<IntegerPair> CODEC`  
  _final_
- `Integer left`  
  _private_
- `Integer right`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `IntegerPair fromPair(@Nonnull Pair<Integer, Integer> pair)`  
  _static_
- **method** `Integer getLeft()`  
  _public_
- **method** `Integer getRight()`  
  _public_
- **method** `public IntegerPair()`
- **method** `public IntegerPair(Integer left, Integer right)`
- **ctor** `of(this.left, this.right)`
- **method** `Integer> toPair()`

### class `IntegerStringPair`

```java
static class IntegerStringPair
```

#### Fields

- `BuilderCodec<IntegerStringPair> CODEC`  
  _final_
- `Integer left`  
  _private_
- `String right`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `IntegerStringPair fromPair(@Nonnull Pair<Integer, String> pair)`  
  _static_
- **method** `Integer getLeft()`  
  _public_
- **method** `String getRight()`  
  _public_
- **method** `public IntegerStringPair()`
- **method** `public IntegerStringPair(Integer left, String right)`
- **ctor** `of(this.left, this.right)`
- **method** `String> toPair()`

