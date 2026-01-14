# builtin/hytalegenerator/iterators/ForwardIntIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/iterators/ForwardIntIterator.java`

## Types

### class `ForwardIntIterator`

```java
public class ForwardIntIterator implements IntIterator, Iterator<Integer>
```

#### Fields

- `ForwardIntIterator clone`
- `return clone`
- `int current`  
  _private_
- `int max`  
  _private_

#### Methods / Constructors

- **method** `ForwardIntIterator clone()`  
  _public_
- **method** `public ForwardIntIterator(int min, int maxExclusive)`
- **method** `private ForwardIntIterator()`
- **method** `new ForwardIntIterator()`
- **method** `Integer getCurrent()`  
  _public_
- **method** `boolean hasNext()`  
  _public_
- **method** `new IllegalArgumentException("Start greater than end.")`
- **method** `Integer next()`  
  _public_
- **method** `int nextInt()`  
  _public_
- **ctor** `return(this.current < this.max)`
- **ctor** `valueOf(++this.current)`
- **ctor** `valueOf(this.current)`

