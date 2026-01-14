# component/ComponentAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/ComponentAccessor.java`
- **Package:** `com.hypixel.hytale.component`

## Imports

- `com.hypixel.hytale.component.event.EntityEventType`
- `com.hypixel.hytale.component.event.WorldEventType`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `ComponentAccessor`

```java
public interface ComponentAccessor
```

#### Methods / Constructors

- **method** `void addComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType, @Nonnull T paramT)`
- **method** `T addComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType)`
- **method** `Ref<ECS_TYPE>[] addEntities(@Nonnull Holder<ECS_TYPE>[] paramArrayOfHolder, @Nonnull AddReason paramAddReason)`
- **method** `Ref<ECS_TYPE> addEntity(@Nonnull Holder<ECS_TYPE> paramHolder, @Nonnull AddReason paramAddReason)`
- **method** `T ensureAndGetComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType)`
- **method** `Archetype<ECS_TYPE> getArchetype(@Nonnull Ref<ECS_TYPE> paramRef)`
- **method** `T getComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType)`
- **method** `ECS_TYPE getExternalData()`
- **method** `T getResource(@Nonnull ResourceType<ECS_TYPE, T> paramResourceType)`
- **method** `void invoke(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull Event paramEvent)`
- **method** `void invoke(@Nonnull EntityEventType<ECS_TYPE, Event> paramEntityEventType, @Nonnull Ref<ECS_TYPE> paramRef, @Nonnull Event paramEvent)`
- **method** `void invoke(@Nonnull Event paramEvent)`
- **method** `void invoke(@Nonnull WorldEventType<ECS_TYPE, Event> paramWorldEventType, @Nonnull Event paramEvent)`
- **method** `void putComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType, @Nonnull T paramT)`
- **method** `void removeComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType)`
- **method** `Holder<ECS_TYPE> removeEntity(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull Holder<ECS_TYPE> paramHolder, @Nonnull RemoveReason paramRemoveReason)`
- **method** `void tryRemoveComponent(@Nonnull Ref<ECS_TYPE> paramRef, @Nonnull ComponentType<ECS_TYPE, T> paramComponentType)`

