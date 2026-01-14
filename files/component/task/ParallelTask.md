# component/task/ParallelTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/task/ParallelTask.java`

## Types

### class `ParallelTask`

```java
public class ParallelTask extends IntConsumer> /* */
```

#### Fields

- `int i`
- `int i`
- `int i`
- `boolean running`  
  _volatile_
- `int size`  
  _private_
- `ParallelRangeTask<D>[] subTasks`  
  _private_
- `Supplier<D> supplier`  
  _final_

#### Methods / Constructors

- **method** `ParallelRangeTask<D> appendTask()`  
  _public_
- **method** `void compute()`  
  _public_
- **ctor** `compute()`
- **method** `void doInvoke()`  
  _public_
- **ctor** `for(int i = this.size; i < this.subTasks.length; i++)`
- **ctor** `for(int i = 0; i < this.size - 1; i++)`
- **ctor** `for(i = 0; i < this.size; i++)`
- **ctor** `for(i = 0; i < this.size; i++)`
- **ctor** `fork()`
- **method** `ParallelRangeTask<D> get(int i)`  
  _public_
- **ctor** `if(this.subTasks.length <= this.size)`
- **method** `new IllegalStateException("Parallel task has already been started")`
- **method** `new IllegalStateException("Parallel task has already been started")`
- **method** `void init()`  
  _public_
- **ctor** `invoke()`
- **method** `public ParallelTask(Supplier<D> supplier)`
- **method** `public ParallelTask(CountedCompleter<?> completer, Supplier<D> supplier)`
- **method** `void reinitialize()`  
  _public_
- **ctor** `reinitialize()`
- **ctor** `reinitialize()`
- **ctor** `setPendingCount(this.size - 1)`
- **method** `int size()`  
  _public_
- **ctor** `super(completer)`

