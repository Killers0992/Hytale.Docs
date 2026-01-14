# server/npc/instructions/Action.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/instructions/Action.java`

## Types

### interface `Action`

```java
public interface Action extends RoleStateChange, IAnnotatedComponent, IComponentExecutionControl
```

#### Fields

- `Action[] EMPTY_ARRAY`  
  _final_

#### Methods / Constructors

- **method** `void activate(Role paramRole, InfoProvider paramInfoProvider)`
- **method** `boolean canExecute(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, @Nullable InfoProvider paramInfoProvider, double paramDouble, @Nonnull Store<EntityStore> paramStore)`
- **method** `void deactivate(Role paramRole, InfoProvider paramInfoProvider)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> paramRef, @Nonnull Role paramRole, @Nullable InfoProvider paramInfoProvider, double paramDouble, @Nonnull Store<EntityStore> paramStore)`
- **method** `boolean isActivated()`

