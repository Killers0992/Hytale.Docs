# codec/validation/Validators.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/validation/Validators.java`

## Types

### class `Validators`

```java
public class Validators
```

#### Methods / Constructors

- **method** `Validator<T[]> arraySize(int size)`
- **method** `Validator<T[]> arraySizeRange(int min, int max)`
- **method** `new ArraySizeRangeValidator(min, max)`
- **method** `new ArraySizeValidator(size)`
- **method** `DeprecatedValidator<T> deprecated()`
- **method** `Validator<double[]> doubleArraySize(int size)`  
  _static_
- **method** `new DoubleArraySizeValidator(size)`
- **method** `Validator<T> equal(@Nonnull T value)`
- **method** `Validator<T> greaterThan(T greaterThan)`
- **method** `Validator<T> greaterThanOrEqual(T greaterThan)`
- **method** `Validator<T> insideRange(T greaterthan, T lessThan)`
- **method** `Validator<int[]> intArraySize(int size)`  
  _static_
- **method** `new IntArraySizeValidator(size)`
- **method** `Validator<T> lessThan(T lessThan)`
- **method** `Validator<List<T>> listItem(Validator<T> validator)`
- **method** `new ListValidator(validator)`
- **method** `Validator<T> max(T max)`
- **method** `Validator<T> min(T min)`
- **method** `Validator<double[]> monotonicSequentialDoubleArrayValidator()`  
  _static_
- **method** `Validator<T[]> nonEmptyArray()`
- **method** `Validator<double[]> nonEmptyDoubleArray()`  
  _static_
- **method** `Validator<float[]> nonEmptyFloatArray()`  
  _static_
- **method** `V>> nonEmptyMap()`
- **method** `Validator<String> nonEmptyString()`  
  _static_
- **method** `Validator<T> nonNull()`
- **method** `ArrayValidator<T> nonNullArrayElements()`
- **method** `Validator<T> notEqual(@Nonnull T value)`
- **method** `Validator<T> or(Validator<T>... validators)`
- **method** `Validator<T> range(T min, T max)`
- **method** `?>> requiredMapKeysValidator(T[] array)`
- **method** `Validator<T[]> uniqueInArray()`
- **method** `Validator<double[]> weaklyMonotonicSequentialDoubleArrayValidator()`  
  _static_

