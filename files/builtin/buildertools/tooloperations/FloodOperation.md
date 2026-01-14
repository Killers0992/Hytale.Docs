# builtin/buildertools/tooloperations/FloodOperation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/tooloperations/FloodOperation.java`

## Types

### class `FloodOperation`

```java
public class FloodOperation extends ToolOperation /* */
```

#### Fields

- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `int targetBlock`
- `BlockPattern targetPattern`
- `return true`

#### Methods / Constructors

- **method** `void execute(ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean execute0(int x, int y, int z)`
- **ctor** `firstBlock()`
- **ctor** `flood(this.edit, this.x, this.y + this.originOffsetY, this.z, this.shapeRange, this.shapeHeight, this.pattern, targetBlock)`
- **method** `public FloodOperation(@Nonnull Ref<EntityStore> ref, @Nonnull Player player, @Nonnull BuilderToolOnUseInteraction packet, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `get("TargetBlock")`
- **ctor** `super(ref, packet, componentAccessor)`

