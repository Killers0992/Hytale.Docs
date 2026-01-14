# server/core/ui/builder/UIEventBuilder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/ui/builder/UIEventBuilder.java`

## Types

### class `UIEventBuilder`

```java
public class UIEventBuilder
```

#### Fields

- `String dataString`
- `CustomUIEventBinding[] EMPTY_EVENT_BINDING_ARRAY`  
  _final_
- `List<CustomUIEventBinding> events`  
  _final_
- `ExtraInfo extraInfo`
- `HytaleLogger LOGGER`  
  _final_
- `return this`

#### Methods / Constructors

- **method** `UIEventBuilder addEventBinding(CustomUIEventBindingType type, String selector)`  
  _public_
- **method** `UIEventBuilder addEventBinding(CustomUIEventBindingType type, String selector, boolean locksInterface)`  
  _public_
- **method** `return addEventBinding(type, selector, null, locksInterface)`
- **method** `UIEventBuilder addEventBinding(CustomUIEventBindingType type, String selector, EventData data)`  
  _public_
- **method** `return addEventBinding(type, selector, data, true)`
- **method** `UIEventBuilder addEventBinding(CustomUIEventBindingType type, String selector, @Nullable EventData data, boolean locksInterface)`  
  _public_
- **ctor** `forEnclosingClass()`
- **ctor** `get()`
- **method** `CustomUIEventBinding[] getEvents()`  
  _public_
- **ctor** `if(data != null)`
- **ctor** `logOrThrowValidatorExceptions(LOGGER)`
- **method** `new ObjectArrayList()`
- **ctor** `toArray(x$0 -> new CustomUIEventBinding[x$0])`
- **ctor** `toJson()`

