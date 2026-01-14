# component/system/RefChangeSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/RefChangeSystem.java`
- **Package:** `com.hypixel.hytale.component.system`

## Imports

- `com.hypixel.hytale.component.CommandBuffer`
- `com.hypixel.hytale.component.Component`
- `com.hypixel.hytale.component.ComponentType`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.Store`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### class `RefChangeSystem`

```java
abstract class RefChangeSystem extends Component<ECS_TYPE>> implements QuerySystem<ECS_TYPE>
```

#### Methods / Constructors

- **method** `T> componentType()`
- **method** `void onComponentAdded(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull T paramT, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_
- **method** `void onComponentRemoved(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull T paramT, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_
- **method** `void onComponentSet(@Nonnull Ref<ECS_TYPE> paramRef, @Nullable T paramT1, @Nonnull T paramT2, @Nonnull Store<ECS_TYPE> paramStore, @Nonnull CommandBuffer<ECS_TYPE> paramCommandBuffer)`  
  _abstract_

