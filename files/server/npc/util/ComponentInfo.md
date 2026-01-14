# server/npc/util/ComponentInfo.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/ComponentInfo.java`

## Types

### class `ComponentInfo`

```java
public class ComponentInfo
```

#### Fields

- `String fieldIndent`
- `List<String> fields`  
  _final_
- `int index`  
  _final_
- `String name`  
  _final_
- `int nestingDepth`  
  _final_
- `StringBuilder sb`

#### Methods / Constructors

- **ctor** `add(field)`
- **method** `void addField(String field)`  
  _public_
- **ctor** `append("] ")`
- **ctor** `append(this.name)`
- **ctor** `append(field)`
- **method** `public ComponentInfo(String name, int index, int nestingDepth)`
- **ctor** `for(String field : this.fields)`
- **method** `List<String> getFields()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `new ObjectArrayList()`
- **ctor** `repeat(this.nestingDepth + 1)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

