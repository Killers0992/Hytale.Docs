# server/npc/interactions/ContextualUseNPCInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/interactions/ContextualUseNPCInteraction.java`

## Types

### class `ContextualUseNPCInteraction`

```java
public class ContextualUseNPCInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<ContextualUseNPCInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String context`  
  _protected_
- `NPCEntity npcComponent`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `addContextualInteraction(ref, this.context)`
- **ctor** `build()`
- **method** `public ContextualUseNPCInteraction(String id)`
- **method** `protected ContextualUseNPCInteraction()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getTargetEntity()`
- **ctor** `if(targetRef == null)`
- **ctor** `if(playerComponent == null)`
- **ctor** `if(npcComponent == null)`
- **ctor** `log("UseNPCInteraction requires a Player but was used for: %s", ref)`
- **ctor** `log("UseNPCInteraction requires a target NPC")`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

