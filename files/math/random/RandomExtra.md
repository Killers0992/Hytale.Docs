# math/random/RandomExtra.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/random/RandomExtra.java`

## Types

### class `RandomExtra`

```java
final class RandomExtra
```

#### Fields

- `double a`
- `double b`
- `ThreadLocalRandom current`
- `T element`
- `F f`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `T> i`
- `int i`
- `int i`
- `int i`
- `int i`
- `return i`
- `int j`
- `int j`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ThreadLocalRandom random`
- `double randomWeight`
- `T result`
- `return result`
- `T result`
- `return result`
- `T result`
- `return result`
- `T result`
- `return result`
- `T result`
- `return result`
- `int selected`
- `int selected`
- `double sum`
- `double sumWeights`
- `int sumWeights`
- `int sumWeights`
- `double sumWeights`
- `T t`
- `T t`
- `return vec`

#### Methods / Constructors

- **ctor** `add(element)`
- **ctor** `add(f)`
- **ctor** `add(element)`
- **ctor** `applyAsDouble(result)`
- **ctor** `applyAsDouble(t)`
- **ctor** `applyAsDouble(result)`
- **ctor** `applyAsDouble(result, meta)`
- **ctor** `applyAsInt(result)`
- **ctor** `applyAsInt(t)`
- **ctor** `applyAsInt(result)`
- **ctor** `current()`
- **ctor** `current()`
- **ctor** `for(int i = 0; i < input.size()`
- **ctor** `for(int i = 0; i < input.size()`
- **ctor** `for(double weight : weights)`
- **ctor** `for(int i = 0; i < weights.length - 1; i++)`
- **ctor** `get(i)`
- **ctor** `if(sumWeights == 0.0D)`
- **ctor** `if(sumWeights == 0)`
- **ctor** `if(sumWeights == 0)`
- **ctor** `if(sumWeights == 0.0D)`
- **ctor** `if(sumWeights == 0.0D)`
- **ctor** `if(selected < count)`
- **ctor** `if(j < count)`
- **ctor** `if(f != null)`
- **ctor** `if(selected < count)`
- **ctor** `if(j < count)`
- **ctor** `if(randomWeight <= 0.0D)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **method** `Vector3d jitter(@Nonnull Vector3d vec, double maxRange)`  
  _static_
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `nextBoolean()`
- **ctor** `nextDouble()`
- **ctor** `nextDouble()`
- **ctor** `nextDouble()`
- **ctor** `nextDouble()`
- **ctor** `nextDouble()`
- **ctor** `nextDouble(sum)`
- **ctor** `nextInt(bound)`
- **method** `int pickWeightedIndex(@Nonnull double[] weights)`  
  _static_
- **method** `double randomBinomial()`  
  _static_
- **method** `boolean randomBoolean()`  
  _static_
- **method** `Duration randomDuration(@Nonnull Duration from, @Nonnull Duration to)`  
  _static_
- **method** `T randomElement(@Nonnull List<T> collection)`
- **method** `T randomIntWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull ToIntFunction<T> weight)`
- **method** `return randomIntWeightedElement(elements, weight, sumWeights)`
- **method** `T randomIntWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull ToIntFunction<T> weight, int sumWeights)`
- **method** `double randomRange(@Nonnull double[] range)`  
  _static_
- **method** `return randomRange(range[0], range[1])`
- **method** `double randomRange(double from, double to)`  
  _static_
- **method** `float randomRange(@Nonnull float[] range)`  
  _static_
- **method** `return randomRange(range[0], range[1])`
- **method** `float randomRange(float from, float to)`  
  _static_
- **method** `int randomRange(int bound)`  
  _static_
- **method** `int randomRange(@Nonnull int[] range)`  
  _static_
- **method** `return randomRange(range[0], range[1])`
- **method** `int randomRange(int from, int to)`  
  _static_
- **method** `long randomRange(long from, long to)`  
  _static_
- **ctor** `randomRange(sumWeights)`
- **ctor** `randomRange(sumWeights)`
- **ctor** `randomRange(selected + 1)`
- **ctor** `randomRange(selected + 1)`
- **ctor** `randomRange(count + 1)`
- **method** `T randomWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull ToDoubleFunction<T> weight)`
- **method** `return randomWeightedElement(elements, weight, sumWeights)`
- **method** `T randomWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull ToDoubleFunction<T> weight, double sumWeights)`
- **method** `T randomWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull Predicate<T> filter, @Nonnull ToDoubleFunction<T> weight)`
- **method** `return randomWeightedElement(elements, filter, weight, sumWeights)`
- **method** `T randomWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull Predicate<T> filter, @Nonnull ToDoubleFunction<T> weight, double sumWeights)`
- **method** `T randomWeightedElement(@Nonnull Collection<? extends T> elements, @Nonnull BiPredicate<T, U> filter, @Nonnull ToDoubleBiFunction<T, U> weight, double sumWeights, U meta)`
- **method** `T randomWeightedElementFiltered(@Nonnull Collection<? extends T> elements, @Nonnull Predicate<T> filter, @Nonnull ToIntFunction<T> weight)`
- **method** `return randomWeightedElementFiltered(elements, filter, weight, sumWeights)`
- **method** `T randomWeightedElementFiltered(@Nonnull Collection<? extends T> elements, @Nonnull Predicate<T> filter, @Nonnull ToIntFunction<T> weight, int sumWeights)`
- **method** `void reservoirSample(@Nonnull List<T> input, @Nonnull Predicate<T> matcher, int count, @Nonnull List<T> picked)`
- **method** `void reservoirSample(@Nonnull S input, @Nonnull TriFunction<E, G, H, F> filter, int count, @Nonnull T picked, G g, H h)`
- **method** `void reservoirSample(E element, int count, @Nonnull T picked)`
- **ctor** `set(j, element)`
- **ctor** `set(j, f)`
- **ctor** `set(i, element)`

