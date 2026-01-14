# server/core/modules/interaction/interaction/config/data/SingleCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/data/SingleCollector.java`

## Types

### class `SingleCollector`

```java
public class SingleCollector implements Collector /* */
```

#### Fields

- `T> function`
- `T result`  
  _private_

#### Methods / Constructors

- **ctor** `apply(tag, context, interaction)`
- **method** `boolean collect(@Nonnull CollectorTag tag, @Nonnull InteractionContext context, @Nonnull Interaction interaction)`  
  _public_
- **method** `void finished()`  
  _public_
- **method** `T getResult()`  
  _public_
- **method** `void into(@Nonnull InteractionContext context, Interaction interaction)`  
  _public_
- **method** `void outof()`  
  _public_
- **ctor** `return(this.result != null)`
- **method** `public SingleCollector(TriFunction<CollectorTag, InteractionContext, Interaction, T> function)`
- **method** `void start()`  
  _public_

