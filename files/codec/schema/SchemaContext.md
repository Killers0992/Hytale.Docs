# codec/schema/SchemaContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/codec/schema/SchemaContext.java`

## Types

### class `SchemaContext`

```java
public class SchemaContext
```

#### Fields

- `BuilderCodec<T> builderCodec`
- `Schema c`
- `return c`
- `int count`
- `int count`
- `Schema> definitions`
- `String file`
- `String> fileReferences`
- `String n`
- `String n`
- `String name`
- `String name`
- `String name`
- `Object2IntMap<String> nameCollisionCount`  
  _final_
- `NamedSchema namedSchema`
- `String> nameMap`
- `return null`
- `Schema> otherDefinitions`
- `Schema ref`
- `return ref`

#### Methods / Constructors

- **method** `void addFileReference(@Nonnull String fileName, @Nonnull SchemaConvertable<?> codec)`  
  _public_
- **ctor** `get(codec)`
- **ctor** `get(name)`
- **method** `Schema> getDefinitions()`
- **method** `Schema getFileReference(@Nonnull SchemaConvertable<?> codec)`  
  _public_
- **ctor** `getFileReference(convertable)`
- **ctor** `getInt(n)`
- **ctor** `getInt(n)`
- **method** `Schema> getOtherDefinitions()`
- **method** `Schema getRawDefinition(@Nonnull BuilderCodec<?> codec)`  
  _public_
- **method** `Schema getRawDefinition(@Nonnull NamedSchema namedSchema)`  
  _public_
- **ctor** `getSchemaName()`
- **ctor** `getSimpleName()`
- **ctor** `if(file != null)`
- **ctor** `if(convertable instanceof BuilderCodec)`
- **ctor** `if(def != null)`
- **ctor** `if(convertable instanceof NamedSchema)`
- **ctor** `init()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectLinkedOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(codec, fileName + "#")`
- **ctor** `put(name, NullSchema.INSTANCE)`
- **ctor** `put(name, NullSchema.INSTANCE)`
- **ctor** `put(n, count + 1)`
- **ctor** `put(n, count + 1)`
- **ctor** `ref(file)`
- **ctor** `ref("common.json#/definitions/" + name)`
- **ctor** `ref("other.json#/definitions/" + name)`
- **method** `Schema refDefinition(@Nonnull SchemaConvertable<?> codec)`  
  _public_
- **method** `return refDefinition(codec, null)`
- **method** `Schema refDefinition(@Nonnull SchemaConvertable<T> convertable, @Nullable T def)`
- **ctor** `resolveName(builderCodec)`
- **ctor** `resolveName(namedSchema)`
- **ctor** `resolveName(codec)`
- **method** `String resolveName(@Nonnull NamedSchema namedSchema)`  
  _private_
- **method** `String resolveName(@Nonnull BuilderCodec<?> codec)`  
  _private_
- **ctor** `toSchema(this, def)`

