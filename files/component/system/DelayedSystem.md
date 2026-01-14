# component/system/DelayedSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/system/DelayedSystem.java`

## Types

### class `DelayedSystem`

```java
abstract class DelayedSystem extends TickingSystem<ECS_TYPE> /* */
```

#### Fields

- `Data<ECS_TYPE> data`
- `Data<ECS_TYPE> data`
- `return data`
- `float dt`  
  _private_
- `float fullDeltaTime`
- `float intervalSec`  
  _final_
- `Data<ECS_TYPE>> resourceType`

#### Methods / Constructors

- **method** `Resource<ECS_TYPE> clone()`  
  _public_
- **method** `new Data()`
- **method** `public DelayedSystem(float intervalSec)`
- **ctor** `delayedTick(fullDeltaTime, systemIndex, store)`
- **method** `void delayedTick(float paramFloat, int paramInt, @Nonnull Store<ECS_TYPE> paramStore)`  
  _abstract_
- **method** `float getIntervalSec()`  
  _public_
- **ctor** `getResource(this.resourceType)`
- **method** `Data<ECS_TYPE>> getResourceType()`
- **ctor** `if(data.dt >= this.intervalSec)`
- **ctor** `registerResource(Data.class, Data::new)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ECS_TYPE> store)`  
  _public_

### class `Data`

```java
static class Data implements Resource<ECS_TYPE> /* */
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

