# server/npc/corecomponents/audiovisual/ActionModelAttachment.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/audiovisual/ActionModelAttachment.java`

## Types

### class `ActionModelAttachment`

```java
public class ActionModelAttachment extends ActionBase /* */
```

#### Fields

- `String attachment`  
  _final_
- `Model model`
- `ModelAsset modelAsset`
- `ModelComponent modelComponent`
- `NPCEntity npcComponent`
- `String> randomAttachments`
- `Role role`
- `float scale`
- `String slot`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `public ActionModelAttachment(@Nonnull BuilderActionModelAttachment builder, @Nonnull BuilderSupport support)`
- **ctor** `createScaledModel(modelAsset, scale, randomAttachments)`
- **method** `boolean execute(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, InfoProvider sensorInfo, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `execute(ref, role, sensorInfo, dt, store)`
- **ctor** `getAttachment(support)`
- **ctor** `getModel()`
- **ctor** `getRole()`
- **ctor** `getScale()`
- **ctor** `getSlot(support)`
- **method** `new IllegalArgumentException("Slot must be specified!")`
- **ctor** `put(slot, attachment)`
- **ctor** `remove(slot)`
- **method** `void setModelAttachment(@Nonnull Ref<EntityStore> ref, @Nonnull String slot, @Nullable String attachment, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_

