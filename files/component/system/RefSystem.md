# component/system/RefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/RefSystem.java`
- **Package:** `com.hypixel.hytale.component.system`

## Imports

- `com.hypixel.hytale.component.AddReason`
- `com.hypixel.hytale.component.CommandBuffer`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.RemoveReason`
- `com.hypixel.hytale.component.Store`
- `javax.annotation.Nonnull`

## Types

### class `RefSystem`

```java
abstract class RefSystem extends System<ECS_TYPE> implements QuerySystem<ECS_TYPE>
```

#### Methods / Constructors

- **method** `void onEntityAdded(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull AddReason paramAddReason, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_
- **method** `void onEntityRemove(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull RemoveReason paramRemoveReason, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_

