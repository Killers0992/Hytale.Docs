# component/system/tick/DelayedEntitySystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/tick/DelayedEntitySystem.java`

## Types

### class `DelayedEntitySystem`

```java
abstract class DelayedEntitySystem extends EntityTickingSystem<ECS_TYPE> /* */
```

#### Fields

- `Data<ECS_TYPE> data`
- `Data<ECS_TYPE> data`
- `return data`
- `float dt`  
  _private_
- `float fullDt`
- `float intervalSec`  
  _final_
- `Data<ECS_TYPE>> resourceType`

#### Methods / Constructors

- **method** `Resource<ECS_TYPE> clone()`  
  _public_
- **method** `new Data()`
- **method** `public DelayedEntitySystem(float intervalSec)`
- **method** `float getIntervalSec()`  
  _public_
- **ctor** `getResource(this.resourceType)`
- **method** `Data<ECS_TYPE>> getResourceType()`
- **ctor** `if(data.dt >= this.intervalSec)`
- **ctor** `registerResource(Data.class, Data::new)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ECS_TYPE> store)`  
  _public_
- **ctor** `tick(fullDt, systemIndex, store)`

### class `Data`

```java
static class Data implements Resource<ECS_TYPE>
```

#### Fields

- `Data<ECS_TYPE> data`
- `return data`
- `float dt`  
  _private_

#### Methods / Constructors

- **method** `Resource<ECS_TYPE> clone()`  
  _public_
- **method** `new Data()`

