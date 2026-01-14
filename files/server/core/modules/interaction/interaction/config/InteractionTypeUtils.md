# server/core/modules/interaction/interaction/config/InteractionTypeUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/InteractionTypeUtils.java`

## Types

### class `InteractionTypeUtils`

```java
public class InteractionTypeUtils
```

#### Fields

- `float DEFAULT_COOLDOWN`  
  _final_
- `Set<InteractionType>> DEFAULT_INTERACTION_BLOCKED_BY`
- `Set<InteractionType> STANDARD_INPUT`  
  _final_

#### Methods / Constructors

- **method** `float getDefaultCooldown(@Nonnull InteractionType type)`  
  _static_
- **method** `boolean isCollisionType(@Nonnull InteractionType type)`  
  _static_
- **ctor** `of(InteractionType.Primary, new InteractionType[] { InteractionType.Secondary, InteractionType.Ability1, InteractionType.Ability2, InteractionType.Ability3, InteractionType.Use, InteractionType.Pick, InteractionType.SwapFrom, InteractionType.SwapTo })`
- **ctor** `return(type == InteractionType.Collision || type == InteractionType.CollisionEnter || type == InteractionType.CollisionLeave)`
- **ctor** `switch(type)`

