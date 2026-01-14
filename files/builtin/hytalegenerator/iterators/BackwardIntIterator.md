# builtin/hytalegenerator/iterators/BackwardIntIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/iterators/BackwardIntIterator.java`

## Types

### class `BackwardIntIterator`

```java
public class BackwardIntIterator implements IntIterator, Iterator<Integer>
```

#### Fields

- `BackwardIntIterator clone`
- `return clone`
- `int current`  
  _private_
- `int min`  
  _private_

#### Methods / Constructors

- **method** `public BackwardIntIterator(int min, int maxExclusive)`
- **method** `private BackwardIntIterator()`
- **method** `new BackwardIntIterator()`
- **method** `BackwardIntIterator clone()`  
  _public_
- **method** `Integer getCurrent()`  
  _public_
- **method** `boolean hasNext()`  
  _public_
- **method** `new IllegalArgumentException("Start greater than end.")`
- **method** `Integer next()`  
  _public_
- **method** `int nextInt()`  
  _public_
- **ctor** `return(this.current > this.min)`
- **ctor** `valueOf(--this.current)`
- **ctor** `valueOf(this.current)`

