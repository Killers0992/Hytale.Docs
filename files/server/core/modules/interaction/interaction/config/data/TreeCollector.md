# server/core/modules/interaction/interaction/config/data/TreeCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/data/TreeCollector.java`

## Types

### class `TreeCollector`

```java
public class TreeCollector implements Collector /* */
```

#### Fields

- `Node<T>[] children`  
  _private_
- `Node<T> current`  
  _private_
- `T data`  
  _private_
- `Node[] EMPTY_ARRAY`  
  _final_
- `return false`
- `T> function`
- `Node<T> parent`  
  _final_
- `Node<T> root`  
  _private_

#### Methods / Constructors

- **ctor** `apply(tag, context, interaction)`
- **method** `boolean collect(@Nonnull CollectorTag tag, @Nonnull InteractionContext context, @Nonnull Interaction interaction)`  
  _public_
- **ctor** `copyOf(this.current.children, this.current.children.length + 1)`
- **method** `void finished()`  
  _public_
- **method** `Node<T>[] getChildren()`  
  _public_
- **method** `T getData()`  
  _public_
- **method** `Node<T> getParent()`  
  _public_
- **method** `Node<T> getRoot()`  
  _public_
- **ctor** `if(this.current.children != null)`
- **method** `void into(@Nonnull InteractionContext context, Interaction interaction)`  
  _public_
- **ctor** `Node(Node<T> parent)`
- **method** `void outof()`  
  _public_
- **method** `void start()`  
  _public_
- **method** `public TreeCollector(TriFunction<CollectorTag, InteractionContext, Interaction, T> function)`

### class `Node`

```java
static class Node
```

#### Fields

- `Node<T>[] children`  
  _private_
- `T data`  
  _private_
- `Node[] EMPTY_ARRAY`  
  _final_
- `Node<T> parent`  
  _final_

#### Methods / Constructors

- **method** `Node<T>[] getChildren()`  
  _public_
- **method** `T getData()`  
  _public_
- **method** `Node<T> getParent()`  
  _public_
- **ctor** `Node(Node<T> parent)`

