# builtin/adventure/memories/memories/npc/NPCMemoryProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/memories/npc/NPCMemoryProvider.java`

## Types

### class `NPCMemoryProvider`

```java
public class NPCMemoryProvider extends MemoryProvider<NPCMemory>
```

#### Fields

- `Int2ObjectMap<BuilderInfo> allBuilders`
- `Builder<?> builder`
- `BuilderInfo builderInfo`
- `String category`
- `double DEFAULT_RADIUS`  
  _final_
- `ExecutionContext executionContext`
- `ExecutionContext executionContext`
- `ExecutionContext executionContext`
- `ExecutionContext executionContext`
- `return false`
- `String memoriesNameOverride`
- `NPCMemory memory`
- `Scope modifierScope`
- `Scope modifierScope`
- `Scope modifierScope`
- `Scope modifierScope`
- `return null`
- `Set<NPCMemory>> object2ObjectOpenHashMap`
- `ObjectIterator<BuilderInfo> objectIterator`
- `ISpawnableWithModel spawnableWithModel`
- `ISpawnableWithModel spawnableWithModel`
- `ISpawnableWithModel spawnableWithModel`
- `ISpawnableWithModel spawnableWithModel`
- `String translationKey`

#### Methods / Constructors

- **ctor** `add(memory)`
- **ctor** `catch(SkipSentryException e)`
- **ctor** `createModifierScope(executionContext)`
- **ctor** `createModifierScope(executionContext)`
- **ctor** `createModifierScope(executionContext)`
- **ctor** `createModifierScope(executionContext)`
- **method** `new ExecutionContext()`
- **method** `new ExecutionContext()`
- **method** `new ExecutionContext()`
- **method** `new ExecutionContext()`
- **ctor** `getAllBuilders()`
- **method** `Set<Memory>> getAllMemories()`
- **ctor** `getBuilder()`
- **ctor** `getCategory(builder)`
- **method** `String getCategory(@Nonnull Builder<?> builder)`  
  _static_
- **ctor** `getMemoriesCategory(executionContext, modifierScope)`
- **ctor** `getMemoriesNameOverride(builder)`
- **method** `String getMemoriesNameOverride(@Nonnull Builder<?> builder)`  
  _static_
- **ctor** `getMemoriesNameOverride(executionContext, modifierScope)`
- **ctor** `getNameTranslationKey(executionContext, modifierScope)`
- **ctor** `getNPCNameTranslationKey(builder)`
- **method** `String getNPCNameTranslationKey(@Nonnull Builder<?> builder)`  
  _static_
- **ctor** `hasNext()`
- **ctor** `if(category == null)`
- **ctor** `if(builder instanceof ISpawnableWithModel)`
- **ctor** `if(builder instanceof ISpawnableWithModel)`
- **ctor** `if(builder instanceof ISpawnableWithModel)`
- **ctor** `if(builder instanceof ISpawnableWithModel)`
- **method** `boolean isMemory(@Nonnull Builder<?> builder)`  
  _static_
- **ctor** `isMemory(executionContext, modifierScope)`
- **ctor** `iterator()`
- **ctor** `next()`
- **method** `new NPCMemory(memoriesNameOverride, translationKey, true)`
- **method** `public NPCMemoryProvider()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `super("NPC", NPCMemory.CODEC, 10.0D)`

