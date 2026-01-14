# server/npc/corecomponents/ISensorEntityCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/ISensorEntityCollector.java`

## Types

### interface `ISensorEntityCollector`

```java
public interface ISensorEntityCollector extends RoleStateChange /* */
```

#### Fields

- `ISensorEntityCollector DEFAULT`  
  _final_

#### Methods / Constructors

- **method** `void cleanup()`  
  _public_
- **method** `void cleanup()`
- **method** `void collectMatching(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void collectMatching(@Nonnull Ref<EntityStore> paramRef1, @Nonnull Ref<EntityStore> paramRef2, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void collectNonMatching(@Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void collectNonMatching(@Nonnull Ref<EntityStore> paramRef, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `void init(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void init(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`
- **method** `boolean terminateOnFirstMatch()`  
  _public_
- **method** `boolean terminateOnFirstMatch()`

