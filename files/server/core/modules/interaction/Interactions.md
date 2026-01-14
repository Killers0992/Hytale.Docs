# server/core/modules/interaction/Interactions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/Interactions.java`

## Types

### class `Interactions`

```java
public class Interactions implements Component<EntityStore> /* */
```

#### Fields

- `Interactions clone`
- `return clone`
- `BuilderCodec<Interactions> CODEC`  
  _final_
- `String interactionHint`  
  _private_
- `String> interactions`
- `boolean isNetworkOutdated`  
  _private_
- `boolean tmp`
- `return tmp`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `boolean consumeNetworkOutdated()`  
  _public_
- **ctor** `get(type)`
- **method** `Interactions> getComponentType()`
- **method** `String getInteractionHint()`  
  _public_
- **method** `String getInteractionId(@Nonnull InteractionType type)`  
  _public_
- **method** `String> getInteractions()`
- **ctor** `getInteractionsComponentType()`
- **method** `public Interactions(@Nonnull Map<InteractionType, String> interactions)`
- **method** `new Interactions(this.interactions)`
- **method** `public Interactions()`
- **ctor** `put(type, interactionId)`
- **method** `void setInteractionHint(@Nullable String interactionHint)`  
  _public_
- **method** `void setInteractionId(@Nonnull InteractionType type, @Nonnull String interactionId)`  
  _public_
- **ctor** `unmodifiableMap(this.interactions)`

