# server/core/modules/interaction/interaction/config/data/ListCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/data/ListCollector.java`

## Types

### class `ListCollector`

```java
public class ListCollector implements Collector /* */
```

#### Fields

- `return false`
- `T> function`
- `List<T> list`  
  _private_

#### Methods / Constructors

- **method** `boolean collect(@Nonnull CollectorTag tag, @Nonnull InteractionContext context, @Nonnull Interaction interaction)`  
  _public_
- **method** `void finished()`  
  _public_
- **method** `List<T> getList()`  
  _public_
- **method** `void into(@Nonnull InteractionContext context, Interaction interaction)`  
  _public_
- **method** `public ListCollector(TriFunction<CollectorTag, InteractionContext, Interaction, T> function)`
- **method** `new ObjectArrayList()`
- **method** `void outof()`  
  _public_
- **method** `void start()`  
  _public_

