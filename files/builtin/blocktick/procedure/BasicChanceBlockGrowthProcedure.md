# builtin/blocktick/procedure/BasicChanceBlockGrowthProcedure.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/blocktick/procedure/BasicChanceBlockGrowthProcedure.java`

## Types

### class `BasicChanceBlockGrowthProcedure`

```java
public class BasicChanceBlockGrowthProcedure extends TickProcedure /* */
```

#### Fields

- `int chance`  
  _protected_
- `int chanceMin`  
  _protected_
- `BuilderCodec<BasicChanceBlockGrowthProcedure> CODEC`  
  _final_
- `boolean nextTicking`  
  _protected_
- `String to`  
  _protected_

#### Methods / Constructors

- **method** `public BasicChanceBlockGrowthProcedure()`
- **method** `public BasicChanceBlockGrowthProcedure(int chanceMin, int chance, String to, boolean nextTicking)`
- **ctor** `build()`
- **method** `boolean executeToBlock(@Nonnull World world, int worldX, int worldY, int worldZ, String to)`  
  _protected_
- **method** `BlockTickStrategy onTick(@Nonnull World world, WorldChunk wc, int worldX, int worldY, int worldZ, int blockId)`  
  _public_
- **method** `boolean runChance()`  
  _protected_
- **ctor** `setBlock(worldX, worldY, worldZ, to)`
- **method** `String toString()`  
  _public_

