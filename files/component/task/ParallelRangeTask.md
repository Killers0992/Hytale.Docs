# component/task/ParallelRangeTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/task/ParallelRangeTask.java`

## Types

### class `ParallelRangeTask`

```java
public class ParallelRangeTask extends IntConsumer>
```

#### Fields

- `D data`  
  _private_
- `int from`  
  _private_
- `int i`
- `int i`
- `int i`
- `int next`
- `int PARALLELISM`  
  _final_
- `int perTask`
- `boolean running`  
  _volatile_
- `int size`  
  _private_
- `SubTask<D>[] subTasks`  
  _final_
- `int TASK_COUNT`  
  _final_
- `return this`
- `int to`  
  _private_

#### Methods / Constructors

- **ctor** `accept(i)`
- **method** `void compute()`  
  _public_
- **ctor** `compute()`
- **method** `void compute()`  
  _public_
- **ctor** `for(int i = 0; i < this.subTasks.length; i++)`
- **ctor** `for(int i = 0; i < this.size - 1; i++)`
- **ctor** `for(int i = this.from; i < this.to; i++)`
- **ctor** `fork()`
- **method** `D get(int i)`  
  _public_
- **ctor** `getData()`
- **method** `D getData()`
- **method** `new IllegalStateException("ParallelRangeTask has already been started")`
- **method** `new IllegalStateException("Failed to distribute the whole range to tasks!")`
- **method** `new IllegalStateException("ParallelRangeTask has already been started")`
- **method** `ParallelRangeTask<D> init(int from, int to)`  
  _public_
- **ctor** `init(from, next)`
- **method** `void init(int from, int to)`
- **ctor** `min(from + perTask, to)`
- **method** `public ParallelRangeTask(@Nonnull Supplier<D> supplier)`
- **method** `public ParallelRangeTask(CountedCompleter<?> completer, @Nonnull Supplier<D> supplier)`
- **ctor** `propagateCompletion()`
- **method** `void reinitialize()`  
  _public_
- **ctor** `reinitialize()`
- **ctor** `reinitialize()`
- **ctor** `reinitialize()`
- **method** `void set(int i, D data)`  
  _public_
- **ctor** `setData(data)`
- **method** `void setData(D data)`
- **ctor** `setPendingCount(this.size - 1)`
- **method** `int size()`  
  _public_
- **ctor** `SubTask(ParallelRangeTask<?> parent, D data)`
- **ctor** `super(completer)`
- **ctor** `super(parent)`
- **ctor** `this(null, supplier)`
- **ctor** `while(this.size < this.subTasks.length && from < to)`

### class `SubTask`

```java
static class SubTask extends IntConsumer>
```

#### Fields

- `D data`  
  _private_
- `int from`  
  _private_
- `int i`
- `int to`  
  _private_

#### Methods / Constructors

- **ctor** `accept(i)`
- **method** `void compute()`  
  _public_
- **ctor** `for(int i = this.from; i < this.to; i++)`
- **method** `D getData()`
- **method** `void init(int from, int to)`
- **ctor** `propagateCompletion()`
- **ctor** `reinitialize()`
- **method** `void setData(D data)`
- **ctor** `SubTask(ParallelRangeTask<?> parent, D data)`
- **ctor** `super(parent)`

