# server/core/modules/migrations/EntityMigration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/migrations/EntityMigration.java`

## Types

### class `EntityMigration`

```java
abstract class EntityMigration implements Migration
```

#### Fields

- `IntFunction<ExtraInfo> extraInfoSupplier`  
  _private_
- `Class<T> tClass`  
  _private_

#### Methods / Constructors

- **method** `public EntityMigration(Class<T> tClass, IntFunction<ExtraInfo> extraInfoSupplier)`
- **method** `boolean migrate(T paramT)`  
  _abstract_
- **method** `void run(WorldChunk chunk)`  
  _final_
- **method** `new UnsupportedOperationException("Not implemented!")`

