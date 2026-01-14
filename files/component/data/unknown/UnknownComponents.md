# component/data/unknown/UnknownComponents.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/data/unknown/UnknownComponents.java`

## Types

### class `UnknownComponents`

```java
public class UnknownComponents implements Component<ECS_TYPE>
```

#### Fields

- `BsonDocument bsonDocument`
- `BsonValue bsonValue`
- `BuilderCodec<UnknownComponents> CODEC`  
  _final_
- `Component component`
- `ExtraInfo extraInfo`
- `ExtraInfo extraInfo`
- `String ID`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `BsonDocument> unknownComponents`

#### Methods / Constructors

- **method** `void addComponent(String componentId, Component<ECS_TYPE> component, @Nonnull Codec<Component<ECS_TYPE>> codec)`  
  _public_
- **method** `void addComponent(String componentId, @Nonnull TempUnknownComponent<ECS_TYPE> component)`  
  _public_
- **ctor** `build()`
- **method** `Component<ECS_TYPE> clone()`  
  _public_
- **method** `boolean contains(String componentId)`  
  _public_
- **ctor** `containsKey(componentId)`
- **ctor** `encode(component, extraInfo)`
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **ctor** `get()`
- **method** `BsonDocument> getUnknownComponents()`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `remove(componentId)`
- **method** `T removeComponent(String componentId, @Nonnull Codec<T> codec)`
- **method** `public UnknownComponents()`
- **method** `public UnknownComponents(Map<String, BsonDocument> unknownComponents)`

