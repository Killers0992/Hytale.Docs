# server/npc/statetransition/StateTransitionController$IActionListHolder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/statetransition/StateTransitionController$IActionListHolder.java`
- **Package:** `com.hypixel.hytale.server.npc.statetransition`

## Imports

- `com.hypixel.hytale.component.Ref`
- `com.hypixel.hytale.component.Store`
- `com.hypixel.hytale.server.core.universe.world.storage.EntityStore`
- `com.hypixel.hytale.server.npc.instructions.RoleStateChange`
- `com.hypixel.hytale.server.npc.role.Role`
- `com.hypixel.hytale.server.npc.sensorinfo.InfoProvider`

## Types

### interface `IActionListHolder`

```java
interface IActionListHolder extends RoleStateChange
```

#### Methods / Constructors

- **method** `boolean canExecute(Ref<EntityStore> paramRef, Role paramRole, InfoProvider paramInfoProvider, double paramDouble, Store<EntityStore> paramStore)`
- **method** `void clearOnce()`
- **method** `boolean execute(Ref<EntityStore> paramRef, Role paramRole, InfoProvider paramInfoProvider, double paramDouble, Store<EntityStore> paramStore)`
- **method** `boolean hasCompletedRun()`

