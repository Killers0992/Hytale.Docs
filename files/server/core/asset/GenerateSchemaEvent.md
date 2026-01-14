# server/core/asset/GenerateSchemaEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/GenerateSchemaEvent.java`

## Types

### class `GenerateSchemaEvent`

```java
public class GenerateSchemaEvent implements IEvent<Void> /* */
```

#### Fields

- `BsonDocument config`
- `SchemaContext context`  
  _final_
- `Schema> schemas`
- `BsonDocument vsCodeConfig`  
  _final_

#### Methods / Constructors

- **method** `void addSchema(String fileName, Schema schema)`  
  _public_
- **method** `void addSchemaLink(String name, @Nonnull List<String> paths, @Nullable String extension)`  
  _public_
- **method** `new BsonDocument()`
- **method** `public GenerateSchemaEvent(Map<String, Schema> schemas, SchemaContext context, BsonDocument vsCodeConfig)`
- **method** `SchemaContext getContext()`  
  _public_
- **method** `BsonDocument getVsCodeConfig()`  
  _public_
- **ctor** `put(fileName, schema)`

