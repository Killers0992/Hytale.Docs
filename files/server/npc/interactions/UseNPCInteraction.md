# server/npc/interactions/UseNPCInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/interactions/UseNPCInteraction.java`

## Types

### class `UseNPCInteraction`

```java
public class UseNPCInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<UseNPCInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String DEFAULT_ID`  
  _final_
- `RootInteraction DEFAULT_ROOT`  
  _final_
- `InteractionView interactionView`
- `NPCEntity npcComponent`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `addInteraction(playerComponent)`
- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getTargetEntity()`
- **ctor** `getView(InteractionView.class, 0L)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(targetRef == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `log("UseNPCInteraction requires a Player but was used for: %s", ref)`
- **ctor** `log("UseNPCInteraction requires a target NPCEntity but was used for: %s", targetRef)`
- **method** `new RootInteraction("*UseNPC", new String[] { "*UseNPC" })`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `public UseNPCInteraction(String id)`
- **method** `protected UseNPCInteraction()`

