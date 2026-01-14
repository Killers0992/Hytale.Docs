# server/core/universe/world/chunk/palette/BitFieldArr.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/palette/BitFieldArr.java`

## Types

### class `BitFieldArr`

```java
public class BitFieldArr
```

#### Fields

- `byte[] array`  
  _final_
- `int arrIndex`
- `int bitIndex`
- `int bitIndex`
- `int bits`  
  _final_
- `int BITS_PER_INDEX`  
  _final_
- `byte[] bytes`
- `return bytes`
- `int endArrIndex`
- `int endBit`
- `int endBitIndex`
- `int i`
- `<< i`
- `<< i`
- `<< i`
- `<< i`
- `<< i`
- `<< i`
- `int i`
- `int inc`
- `int INDEX_MASK`  
  _final_
- `int LAST_BIT_INDEX`  
  _final_
- `int length`  
  _final_
- `int mask`
- `int mask`
- `StringBuilder sb`
- `int startBit`
- `int value`
- `return value`

#### Methods / Constructors

- **ctor** `arraycopy(this.array, 0, bytes, 0, this.array.length)`
- **ctor** `arraycopy(other.array, 0, this.array, 0, this.array.length)`
- **method** `public BitFieldArr(int bits, int length)`
- **method** `void copyFrom(@Nonnull BitFieldArr other)`  
  _public_
- **ctor** `for(int i = 0; i < this.bits; i++, bitIndex++)`
- **ctor** `for(int i = 0; i < this.bits; i++, bitIndex++)`
- **ctor** `for(byte b : this.array)`
- **method** `int get(int index)`  
  _public_
- **method** `byte[] get()`  
  _public_
- **method** `int getLength()`  
  _public_
- **ctor** `if(arrIndex > endArrIndex || startBit == 7)`
- **ctor** `if(arrIndex == endArrIndex)`
- **ctor** `if(startBit == endBit)`
- **method** `else if(startBit == 0 && endBit == 7)`
- **ctor** `if(startBit == 0)`
- **ctor** `if(bit == 0)`
- **method** `new IllegalArgumentException("The number of bits must be greater than zero.")`
- **method** `new IllegalArgumentException("The length must be greater than zero.")`
- **method** `new IllegalArgumentException("bits must be the same")`
- **method** `new IllegalArgumentException("length must be the same")`
- **method** `void set(int index, int value)`  
  _public_
- **method** `void set(@Nonnull byte[] bytes)`  
  _public_
- **ctor** `setBit(bitIndex, value >> i & 0x1)`
- **method** `void setBit(int bitIndex, int bit)`  
  _private_
- **method** `new StringBuilder()`
- **method** `String toBitString()`  
  _public_
- **ctor** `toString()`

