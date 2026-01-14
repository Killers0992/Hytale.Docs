# server/core/entity/entities/player/pages/choices/ChoiceElement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/choices/ChoiceElement.java`

## Types

### class `ChoiceElement`

```java
abstract class ChoiceElement
```

#### Fields

- `BuilderCodec<ChoiceElement> BASE_CODEC`  
  _final_
- `CodecMapCodec<ChoiceElement> CODEC`  
  _final_
- `String descriptionKey`  
  _protected_
- `String displayNameKey`  
  _protected_
- `return false`
- `ChoiceInteraction[] interactions`  
  _protected_
- `ChoiceRequirement[] requirements`  
  _protected_
- `return true`
- `return true`

#### Methods / Constructors

- **method** `void addButton(UICommandBuilder paramUICommandBuilder, UIEventBuilder paramUIEventBuilder, String paramString, PlayerRef paramPlayerRef)`  
  _abstract_
- **ctor** `build()`
- **method** `boolean canFulfillRequirements(@Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef)`  
  _public_
- **method** `public ChoiceElement(String displayNameKey, String descriptionKey, ChoiceInteraction[] interactions, ChoiceRequirement[] requirements)`
- **method** `protected ChoiceElement()`
- **method** `new CodecMapCodec("Type")`
- **ctor** `for(ChoiceRequirement requirement : this.requirements)`
- **method** `String getDescriptionKey()`  
  _public_
- **method** `String getDisplayNameKey()`  
  _public_
- **method** `ChoiceInteraction[] getInteractions()`  
  _public_
- **method** `ChoiceRequirement[] getRequirements()`  
  _public_
- **method** `String toString()`  
  _public_

