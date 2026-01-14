# server/npc/asset/builder/BuilderFactory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderFactory.java`

## Types

### class `BuilderFactory`

```java
public class BuilderFactory implements SchemaConvertable<Void>, NamedSchema /* */
```

#### Fields

- `Builder<T> builder`
- `return builder`
- `Builder<T> builder`
- `Builder<T> builder`
- `Supplier<Builder<T>>> buildersSuppliers`
- `Class<T> category`  
  _final_
- `ObjectSchema check`
- `ObjectSchema checkType`
- `String COMPONENT_TYPE`  
  _final_
- `Schema cond`
- `String DEFAULT_TYPE`  
  _final_
- `Supplier<Builder<T>> defaultBuilder`  
  _final_
- `JsonElement element`
- `JsonElement element`
- `int index`
- `StringSchema keys`
- `Schema> newProps`
- `Schema root`
- `return root`
- `ObjectSchema schema`
- `Schema schemaRef`
- `Schema schemaRef`
- `Schema[] schemas`
- `return this`
- `Schema type`
- `String typeTag`  
  _final_

#### Methods / Constructors

- **method** `BuilderFactory<T> add(String name, Supplier<Builder<T>> builder)`  
  _public_
- **method** `public BuilderFactory(Class<T> category, String typeTag)`
- **method** `public BuilderFactory(Class<T> category, String typeTag, Supplier<Builder<T>> defaultBuilder)`
- **ctor** `constant(builderName)`
- **method** `Builder<T> createBuilder(@Nonnull JsonElement config)`  
  _public_
- **method** `Builder<T> createBuilder(String name)`  
  _public_
- **method** `Builder<T> createBuilder(@Nonnull JsonObject config, @Nonnull String tag)`  
  _private_
- **ctor** `createBuilder(builderName)`
- **ctor** `get()`
- **ctor** `get(this.typeTag)`
- **ctor** `get()`
- **ctor** `get(tag)`
- **ctor** `get()`
- **ctor** `get()`
- **method** `List<String> getBuilderNames()`  
  _public_
- **method** `Class<T> getCategory()`  
  _public_
- **method** `String getKeyName(@Nonnull JsonElement config)`  
  _public_
- **ctor** `getRawDefinition(builder)`
- **method** `String getSchemaName()`  
  _public_
- **ctor** `getSimpleName()`
- **ctor** `if(this.defaultBuilder == null)`
- **ctor** `if(element == null)`
- **ctor** `if(isRoot)`
- **ctor** `if(this.defaultBuilder != null)`
- **method** `new IllegalArgumentException("Can't add named builder to array builder factory")`
- **method** `new IllegalArgumentException("JSON config cannot be null when creating builder")`
- **method** `new ObjectSchema()`
- **method** `new ObjectSchema()`
- **ctor** `put(name, builder)`
- **ctor** `put(this.typeTag, type)`
- **ctor** `refDefinition(builder)`
- **ctor** `refDefinition(builder)`
- **method** `new Schema()`
- **method** `new Schema()`
- **ctor** `setAnyOf(schemas)`
- **ctor** `setElse(false)`
- **ctor** `setElse(schemaRef)`
- **ctor** `setElse(false)`
- **ctor** `setProperties(newProps)`
- **ctor** `setRequired(new String[] { this.typeTag })`
- **ctor** `setRequired(new String[] { this.typeTag })`
- **ctor** `setThen(schemaRef)`
- **ctor** `setTypeName(name)`
- **method** `new StringSchema()`
- **ctor** `this(category, typeTag, null)`
- **method** `Schema toSchema(@Nonnull SchemaContext context)`  
  _public_
- **method** `return toSchema(context, false)`
- **method** `Schema toSchema(@Nonnull SchemaContext context, boolean isRoot)`  
  _public_
- **method** `Builder<T> tryCreateDefaultBuilder()`  
  _public_

