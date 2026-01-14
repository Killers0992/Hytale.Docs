# server/npc/corecomponents/entity/filters/EntityFilterAttitude.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/entity/filters/EntityFilterAttitude.java`

## Types

### class `EntityFilterAttitude`

```java
public class EntityFilterAttitude extends EntityFilterBase
```

#### Fields

- `Attitude attitude`
- `EnumSet<Attitude> attitudes`  
  _final_
- `int COST`  
  _final_
- `String TYPE`  
  _final_

#### Methods / Constructors

- **method** `int cost()`  
  _public_
- **method** `public EntityFilterAttitude(@Nonnull BuilderEntityFilterAttitude builder, @Nonnull BuilderSupport support)`
- **method** `public EntityFilterAttitude(Attitude[] attitudes)`
- **ctor** `getAttitudes(support)`
- **method** `boolean matchesEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull Role role, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `noneOf(Attitude.class)`
- **method** `void registerWithSupport(@Nonnull Role role)`  
  _public_
- **ctor** `requireAttitudeCache()`

