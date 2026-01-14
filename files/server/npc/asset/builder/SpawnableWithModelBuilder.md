# server/npc/asset/builder/SpawnableWithModelBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/SpawnableWithModelBuilder.java`

## Types

### class `SpawnableWithModelBuilder`

```java
abstract class SpawnableWithModelBuilder extends BuilderBase<T> /* */ implements ISpawnableWithModel /* */ implements ISpawnableWithModel /* */
```

#### Fields

- `IntSet dynamicDependencies`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `add(builderIndex)`
- **method** `void addDynamicDependency(int builderIndex)`  
  _public_
- **ctor** `clear()`
- **method** `void clearDynamicDependencies()`  
  _public_
- **method** `IntSet getDynamicDependencies()`  
  _public_
- **method** `boolean hasDynamicDependencies()`  
  _public_
- **method** `new IntOpenHashSet()`
- **method** `boolean isSpawnable()`  
  _public_
- **ctor** `return(this.dynamicDependencies != null)`

