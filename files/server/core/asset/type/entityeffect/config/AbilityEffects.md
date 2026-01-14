# server/core/asset/type/entityeffect/config/AbilityEffects.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/entityeffect/config/AbilityEffects.java`

## Types

### class `AbilityEffects`

```java
public class AbilityEffects implements NetworkSerializable<AbilityEffects> /* */
```

#### Fields

- `BuilderCodec<AbilityEffects> CODEC`  
  _final_
- `Set<InteractionType> disabled`  
  _protected_
- `AbilityEffects packet`
- `return packet`

#### Methods / Constructors

- **method** `public AbilityEffects(@Nonnull Set<InteractionType> disabled)`
- **method** `protected AbilityEffects()`
- **method** `new AbilityEffects()`
- **ctor** `build()`
- **ctor** `copyOf(disabled)`
- **ctor** `toArray(x$0 -> new InteractionType[x$0])`
- **method** `AbilityEffects toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

