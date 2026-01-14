# builtin/hytalegenerator/framework/cartas/LayeredCarta.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/framework/cartas/LayeredCarta.java`

## Types

### class `LayeredCarta`

```java
public class LayeredCarta extends TriCarta<R> /* */
```

#### Fields

- `List<R> allValues`  
  _final_
- `R defaultValue`  
  _final_
- `List<TriCarta<R>> layers`  
  _final_
- `R result`
- `return result`
- `return this`
- `R value`

#### Methods / Constructors

- **ctor** `add(defaultValue)`
- **ctor** `add(layer)`
- **method** `LayeredCarta<R> addLayer(@Nonnull TriCarta<R> layer)`  
  _public_
- **method** `List<R> allPossibleValues()`  
  _public_
- **method** `R apply(int x, int y, int z, @Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `apply(x, y, z, id)`
- **ctor** `for(TriCarta<R> layer : this.layers)`
- **method** `public LayeredCarta(@Nonnull R defaultValue)`
- **ctor** `requireNonNull(defaultValue)`
- **ctor** `requireNonNull(layer)`
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableList(this.allValues)`

