# builtin/adventure/objectives/admin/ObjectiveAdminPanelPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/admin/ObjectiveAdminPanelPage.java`

## Types

### class `ObjectiveAdminPanelPage`

```java
public class ObjectiveAdminPanelPage extends BasicCustomUIPage
```

#### Fields

- `int index`
- `Collection<Objective> objectives`
- `PlayerRef player`
- `String selector`
- `StringBuilder stringBuilder`
- `Universe universe`

#### Methods / Constructors

- **ctor** `append("Pages/ObjectiveAdminPanelPage.ui")`
- **ctor** `append("#ObjectiveList", "Pages/ObjectiveAdminPanelDataSlot.ui")`
- **ctor** `append(", ")`
- **method** `void build(@Nonnull UICommandBuilder commandBuilder)`  
  _public_
- **ctor** `for(Objective objective : objectives)`
- **ctor** `get()`
- **ctor** `getObjectiveCollection()`
- **ctor** `getPlayer(playerUUID)`
- **method** `public ObjectiveAdminPanelPage(@Nonnull PlayerRef playerRef)`
- **method** `new StringBuilder()`
- **ctor** `super(playerRef, CustomPageLifetime.CanDismiss)`

