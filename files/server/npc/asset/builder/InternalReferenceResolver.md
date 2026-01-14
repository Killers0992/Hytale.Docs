# server/npc/asset/builder/InternalReferenceResolver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/InternalReferenceResolver.java`

## Types

### class `InternalReferenceResolver`

```java
public class InternalReferenceResolver
```

#### Fields

- `BuilderInstructionReference builder`
- `List<BuilderInstructionReference> builders`  
  _final_
- `int dependency`
- `int i`
- `IntIterator i`
- `int index`
- `return index`
- `Object2IntMap<String> indexMap`  
  _private_
- `Int2ObjectMap<String> nameMap`  
  _private_
- `BuilderInstructionReference nextBuilder`
- `IntSet recordedDependencies`  
  _private_

#### Methods / Constructors

- **ctor** `add(null)`
- **ctor** `add(index)`
- **ctor** `add(configName + ": Internal reference builder: " + configName + " doesn't exist")`
- **ctor** `add(configName + ": " + configName)`
- **ctor** `add(index)`
- **method** `void addBuilder(int index, BuilderInstructionReference builder)`  
  _public_
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `defaultReturnValue(-2147483648)`
- **ctor** `for(int i = 0; i < this.builders.size()`
- **ctor** `get(i)`
- **ctor** `get(dependency)`
- **ctor** `get(index)`
- **method** `Builder<T> getBuilder(int index, Class<?> classType)`
- **ctor** `getInt(name)`
- **method** `int getOrCreateIndex(String name)`  
  _public_
- **method** `IntSet getRecordedDependenices()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(index == Integer.MIN_VALUE)`
- **ctor** `if(builder == null)`
- **method** `new IllegalArgumentException("Slot for putting builder must be >= 0 and < the size of the list")`
- **method** `new IllegalArgumentException("Internal references are currently only supported for instruction list")`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `public InternalReferenceResolver()`
- **method** `new IntOpenHashSet()`
- **ctor** `iterator()`
- **ctor** `nextInt()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `void optimise()`  
  _public_
- **ctor** `put(name, index)`
- **ctor** `put(index, name)`
- **ctor** `requireNonNull(builder, "Builder cannot be null when adding as a reference")`
- **ctor** `set(index, builder)`
- **method** `void setRecordDependencies()`  
  _public_
- **ctor** `size()`
- **method** `void stopRecordingDependencies()`  
  _public_
- **method** `void validateInternalReferences(String configName, @Nonnull List<String> errors)`  
  _public_
- **method** `void validateNoCycles(@Nonnull BuilderInstructionReference builder, int index, @Nonnull IntArrayList path)`  
  _private_
- **ctor** `validateNoCycles(nextBuilder, dependency, path)`

