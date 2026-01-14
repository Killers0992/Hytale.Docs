# component/system/HolderSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/HolderSystem.java`
- **Package:** `com.hypixel.hytale.component.system`

## Imports

- `com.hypixel.hytale.component.AddReason`
- `com.hypixel.hytale.component.Holder`
- `com.hypixel.hytale.component.RemoveReason`
- `com.hypixel.hytale.component.Store`
- `javax.annotation.Nonnull`

## Types

### class `HolderSystem`

```java
abstract class HolderSystem extends System<ECS_TYPE> implements QuerySystem<ECS_TYPE>
```

#### Methods / Constructors

- **method** `void onEntityAdd(@Nonnull Holder<ECS_TYPE> paramHolder, @Nonnull AddReason paramAddReason, @Nonnull Store<ECS_TYPE> paramStore)`  
  _abstract_
- **method** `void onEntityRemoved(@Nonnull Holder<ECS_TYPE> paramHolder, @Nonnull RemoveReason paramRemoveReason, @Nonnull Store<ECS_TYPE> paramStore)`  
  _abstract_

