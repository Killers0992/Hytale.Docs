# builtin/buildertools/prefabeditor/PrefabEditorCreationContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabEditorCreationContext.java`
- **Package:** `com.hypixel.hytale.builtin.buildertools.prefabeditor`

## Imports

- `com.hypixel.hytale.builtin.buildertools.prefabeditor.enums.PrefabAlignment`
- `com.hypixel.hytale.builtin.buildertools.prefabeditor.enums.PrefabRootDirectory`
- `com.hypixel.hytale.builtin.buildertools.prefabeditor.enums.PrefabRowSplitMode`
- `com.hypixel.hytale.builtin.buildertools.prefabeditor.enums.PrefabStackingAxis`
- `com.hypixel.hytale.builtin.buildertools.prefabeditor.enums.WorldGenType`
- `com.hypixel.hytale.server.core.entity.entities.Player`
- `com.hypixel.hytale.server.core.universe.PlayerRef`
- `java.nio.file.Path`
- `java.util.List`

## Types

### interface `PrefabEditorCreationContext`

```java
public interface PrefabEditorCreationContext
```

#### Methods / Constructors

- **method** `PrefabAlignment getAlignment()`
- **method** `int getBlocksAboveSurface()`
- **method** `int getBlocksBetweenEachPrefab()`
- **method** `Player getEditor()`
- **method** `PlayerRef getEditorRef()`
- **method** `String getEnvironment()`
- **method** `String getGrassTint()`
- **method** `int getPasteLevelGoal()`
- **method** `List<Path> getPrefabPaths()`
- **method** `PrefabRootDirectory getPrefabRootDirectory()`
- **method** `PrefabRowSplitMode getRowSplitMode()`
- **method** `PrefabStackingAxis getStackingAxis()`
- **method** `List<String> getUnprocessedPrefabPaths()`
- **method** `WorldGenType getWorldGenType()`
- **method** `boolean isWorldTickingEnabled()`
- **method** `boolean loadChildPrefabs()`
- **method** `boolean shouldLoadEntities()`

