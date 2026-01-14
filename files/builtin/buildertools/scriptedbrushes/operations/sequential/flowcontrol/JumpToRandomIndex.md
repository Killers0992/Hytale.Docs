# builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpToRandomIndex.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/operations/sequential/flowcontrol/JumpToRandomIndex.java`

## Types

### class `JumpToRandomIndex`

```java
public class JumpToRandomIndex extends SequenceBrushOperation /* */
```

#### Fields

- `WeightedMap.Builder<String> builder`
- `BuilderCodec<JumpToRandomIndex> CODEC`  
  _final_
- `String indexName`
- `ArrayList<PairCodec.IntegerStringPair> pairs`
- `IWeightedMap<String> variableNameArg`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `if(val == null || val.length == 0)`
- **method** `public JumpToRandomIndex()`
- **ctor** `loadOperatingIndex(indexName)`
- **method** `void modifyBrushConfig(@Nonnull Ref<EntityStore> ref, @Nonnull BrushConfig brushConfig, @Nonnull BrushConfigCommandExecutor brushConfigCommandExecutor, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `super("Jump to Random Stored Index", "Jump the stack execution to a random location in the stack using the specified weights and saved index names", false)`
- **ctor** `toArray(new PairCodec.IntegerStringPair[0])`

