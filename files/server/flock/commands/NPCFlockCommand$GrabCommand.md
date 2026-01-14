# server/flock/commands/NPCFlockCommand$GrabCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/flock/commands/NPCFlockCommand$GrabCommand.java`

## Types

### class `GrabCommand`

```java
public class GrabCommand extends AbstractPlayerCommand /* */
```

#### Fields

- `int count`
- `return false`
- `Ref<EntityStore> flockReference`
- `return true`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **method** `public GrabCommand()`
- **ctor** `if(membership == null)`
- **ctor** `if(flockReference == null)`
- **ctor** `join(ref, flockReference, store)`
- **ctor** `join(targetRef, flockReference, store)`
- **ctor** `super("grab", "server.commands.npc.flock.grab.desc")`

