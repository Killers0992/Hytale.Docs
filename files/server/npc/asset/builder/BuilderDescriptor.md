# server/npc/asset/builder/BuilderDescriptor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/asset/builder/BuilderDescriptor.java`

## Types

### class `BuilderDescriptor`

```java
public class BuilderDescriptor
```

#### Fields

- `return attributeDescriptor`
- `List<BuilderAttributeDescriptor> attributes`  
  _final_
- `String category`  
  _final_
- `String longDescription`  
  _final_
- `String name`  
  _final_
- `List<ProviderEvaluator> providerEvaluators`  
  _final_
- `String shortDescription`  
  _final_
- `BuilderDescriptorState state`  
  _final_
- `Set<String> tags`  
  _final_
- `List<Validator> validators`  
  _final_

#### Methods / Constructors

- **ctor** `add(attributeDescriptor)`
- **ctor** `add(validator)`
- **ctor** `add(providerEvaluator)`
- **method** `BuilderAttributeDescriptor addAttribute(BuilderAttributeDescriptor attributeDescriptor)`  
  _public_
- **method** `BuilderAttributeDescriptor addAttribute(String name, String type, BuilderDescriptorState state, String shortDescription, String longDescription)`  
  _public_
- **method** `void addProviderEvaluator(ProviderEvaluator providerEvaluator)`  
  _public_
- **method** `void addValidator(Validator validator)`  
  _public_
- **method** `public BuilderDescriptor(String name, String category, String shortDescription, String longDescription, Set<String> tags, BuilderDescriptorState state)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`

