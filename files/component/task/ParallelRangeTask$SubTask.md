# component/task/ParallelRangeTask$SubTask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/task/ParallelRangeTask$SubTask.java`

## Types

### class `SubTask`

```java
class SubTask extends IntConsumer> /* */ extends CountedCompleter<Void> /* */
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

