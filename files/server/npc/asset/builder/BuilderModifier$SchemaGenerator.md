# server/npc/asset/builder/BuilderModifier$SchemaGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderModifier$SchemaGenerator.java`

## Types

### class `SchemaGenerator`

```java
class SchemaGenerator implements SchemaConvertable<Void>, NamedSchema /* */
```

#### Fields

- `Schema childSchema`
- `StringSchema combatConfig`
- `SchemaGenerator INSTANCE`  
  _static_
- `ObjectSchema interactionVars`
- `Schema> props`
- `ObjectSchema s`

#### Methods / Constructors

- **method** `String getSchemaName()`  
  _public_
- **method** `new ObjectSchema()`
- **method** `new ObjectSchema()`
- **ctor** `put("_CombatConfig", combatConfig)`
- **ctor** `put("_InteractionVars", interactionVars)`
- **method** `new SchemaGenerator()`
- **ctor** `setAdditionalProperties(childSchema)`
- **ctor** `setProperties(props)`
- **ctor** `setTitle("BuilderModifier")`
- **ctor** `setTitle("Map")`
- **method** `new StringSchema()`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_

