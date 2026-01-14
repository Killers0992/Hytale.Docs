# server/npc/blackboard/view/attitude/IAttitudeProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/blackboard/view/attitude/IAttitudeProvider.java`
- **Package:** `com.hypixel.hytale.server.npc.blackboard.view.attitude`

## Imports

- `com.hypixel.hytale.component.ComponentAccessor`
- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.server.core.asset.type.attitude.Attitude`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.role.Role`
- `javax.annotation.Nonnull`

## Types

### interface `IAttitudeProvider`

```java
public interface IAttitudeProvider
```

#### Fields

- `int OVERRIDE_PRIORITY`  
  _final_

#### Methods / Constructors

- **method** `Attitude getAttitude(@Nonnull Ref<EntityStore> paramRef1, @Nonnull Role paramRole, @Nonnull Ref<EntityStore> paramRef2, @Nonnull ComponentAccessor<EntityStore> paramComponentAccessor)`

