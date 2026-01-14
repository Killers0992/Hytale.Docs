# server/core/modules/interaction/interaction/config/InteractionRules.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/InteractionRules.java`

## Types

### class `InteractionRules`

```java
public class InteractionRules implements NetworkSerializable<InteractionRules> /* */
```

#### Fields

- `Set<InteractionType> blockedBy`  
  _protected_
- `Set<InteractionType> blockedBy`
- `String blockedByBypass`  
  _protected_
- `int blockedByBypassIndex`  
  _protected_
- `Set<InteractionType> blocking`  
  _protected_
- `String blockingBypass`  
  _protected_
- `int blockingBypassIndex`  
  _protected_
- `BuilderCodec<InteractionRules> CODEC`  
  _final_
- `InteractionRules DEFAULT_RULES`  
  _static_
- `return false`
- `return false`
- `Set<InteractionType> interruptedBy`  
  _protected_
- `String interruptedByBypass`  
  _protected_
- `int interruptedByBypassIndex`  
  _protected_
- `Set<InteractionType> interrupting`  
  _protected_
- `String interruptingBypass`  
  _protected_
- `int interruptingBypassIndex`  
  _protected_
- `InteractionRules packet`
- `return packet`
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `emptySet()`
- **ctor** `get(type)`
- **ctor** `getOrCreateTagIndex(i.blockedByBypass)`
- **ctor** `getOrCreateTagIndex(i.blockingBypass)`
- **ctor** `getOrCreateTagIndex(i.interruptedByBypass)`
- **ctor** `getOrCreateTagIndex(i.interruptingBypass)`
- **method** `new InteractionRules()`
- **method** `new InteractionRules()`
- **ctor** `toArray(x$0 -> new InteractionType[x$0])`
- **ctor** `toArray(x$0 -> new InteractionType[x$0])`
- **ctor** `toArray(x$0 -> new InteractionType[x$0])`
- **ctor** `toArray(x$0 -> new InteractionType[x$0])`
- **method** `InteractionRules toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `boolean validateBlocked(@Nonnull InteractionType type, @Nonnull Int2ObjectMap<IntSet> selfTags, @Nonnull InteractionType otherType, @Nonnull Int2ObjectMap<IntSet> otherTags, @Nonnull InteractionRules otherRules)`  
  _public_
- **method** `boolean validateInterrupts(@Nonnull InteractionType type, @Nonnull Int2ObjectMap<IntSet> selfTags, @Nonnull InteractionType otherType, @Nonnull Int2ObjectMap<IntSet> otherTags, @Nonnull InteractionRules otherRules)`  
  _public_

