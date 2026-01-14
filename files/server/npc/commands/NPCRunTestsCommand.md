# server/npc/commands/NPCRunTestsCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCRunTestsCommand.java`

## Types

### class `NPCRunTestsCommand`

```java
public class NPCRunTestsCommand extends AbstractPlayerCommand
```

#### Fields

- `FlagArg abortArg`  
  _final_
- `int builderIndex`
- `NPCTestData data`
- `return data`
- `EntityGroup entityGroupComponent`
- `FlagArg failArg`  
  _final_
- `IntSet failedRoles`  
  _final_
- `Ref<EntityStore> flockReference`
- `int flockSize`
- `int flockSize`
- `IntList flockSizes`  
  _final_
- `int i`
- `int idx`
- `int index`
- `int index`  
  _private_
- `Ref<EntityStore> member`
- `ObjectArrayList<Ref<EntityStore>> members`
- `Message MESSAGE_COMMANDS_NPC_RUN_TESTS_SPECIFY_ROLES`  
  _final_
- `Message msg`
- `NPCEntity npcComponent`
- `NPCEntity> npcPair`
- `NPCPlugin npcPlugin`
- `Ref<EntityStore> npcRef`
- `Ref<EntityStore> npcRef`
- `Ref<EntityStore> npcReference`
- `IntList npcRoles`  
  _final_
- `TransformComponent npcTransformComponent`
- `TransformComponent npcTransformComponent`
- `UUIDComponent npcUUIDComponent`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `FlagArg passArg`  
  _final_
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `TransformComponent playerTransformComponent`
- `Vector3d position`
- `FlagArg presetArg`  
  _final_
- `String result`
- `String roleName`
- `String[] roles`
- `OptionalArg<String> rolesArg`  
  _final_
- `String roleString`
- `Vector3f rotation`
- `UUID targetUUID`  
  _private_
- `NPCTestData testDataComponent`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `add(builderIndex)`
- **ctor** `add(flockSize)`
- **ctor** `addAll(this.npcRoles)`
- **ctor** `catch(NumberFormatException e)`
- **ctor** `cleanupNPC(npcRef, store)`
- **ctor** `cleanupNPC(npcReference, store)`
- **ctor** `cleanupNPC(npcReference, store)`
- **method** `void cleanupNPC(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref, @Nonnull PlayerRef playerRef, @Nonnull World world)`  
  _protected_
- **ctor** `first()`
- **ctor** `for(String role : roles)`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = members.iterator()`
- **ctor** `for(int i = 0; i < testData.npcRoles.size()`
- **ctor** `get(context)`
- **ctor** `get()`
- **method** `NPCTestData> getComponentType()`
- **ctor** `getEntityRef(testDataComponent.targetUUID)`
- **ctor** `getEntityRef(testData.targetUUID)`
- **ctor** `getIndex(role)`
- **ctor** `getInt(index)`
- **ctor** `getInt(i)`
- **ctor** `getNpcTestDataComponentType()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPresetCoverageTestNPCs()`
- **ctor** `getRoleName()`
- **ctor** `getRotation()`
- **ctor** `getRotation()`
- **ctor** `getUuid()`
- **ctor** `hasNext()`
- **ctor** `if(npcRef != null)`
- **ctor** `if(idx > 0)`
- **ctor** `if(builderIndex == Integer.MIN_VALUE)`
- **ctor** `if(testDataComponent.targetUUID == null)`
- **ctor** `if(npcReference != null)`
- **ctor** `if(npcReference != null)`
- **ctor** `if(flockReference != null)`
- **ctor** `if(flockSize > 1)`
- **ctor** `indexOf('#')`
- **ctor** `insert("\n")`
- **method** `new IntArrayList()`
- **method** `new IntArrayList()`
- **method** `new IntOpenHashSet()`
- **ctor** `next()`
- **method** `public NPCRunTestsCommand()`
- **method** `new NPCTestData()`
- **method** `new ObjectArrayList()`
- **ctor** `removeEntity(member, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `reportResults(ref, testDataComponent, store)`
- **ctor** `reportResults(reference, testData, store)`
- **method** `void reportResults(@Nonnull Ref<EntityStore> playerReference, @Nonnull NPCTestData testData, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `second()`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_RUN_TESTS_SPECIFY_ROLES)`
- **ctor** `sendMessage(MESSAGE_COMMANDS_NPC_RUN_TESTS_SPECIFY_ROLES)`
- **ctor** `sendMessage(msg)`
- **ctor** `setNextRole(testDataComponent, ref, store, world)`
- **ctor** `setNextRole(testDataComponent, ref, store, world)`
- **method** `void setNextRole(@Nonnull NPCTestData testData, @Nonnull Ref<EntityStore> reference, @Nonnull Store<EntityStore> store, @Nonnull World world)`  
  _static_
- **ctor** `spawnNPC(reference, testData, testData.index, position, rotation, store)`
- **method** `void spawnNPC(@Nonnull Ref<EntityStore> playerReference, @Nonnull NPCTestData testData, int index, @Nonnull Vector3d position, @Nullable Vector3f rotation, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `split(",")`
- **ctor** `substring(0, idx)`
- **ctor** `super("runtests", "server.commands.npc.runtests.desc")`
- **ctor** `translation("server.commands.npc.runtests.specifyroles")`
- **ctor** `translation("server.commands.npc.runtests.results")`
- **ctor** `withFlagArg("preset", "server.commands.npc.runtests.preset.desc")`
- **ctor** `withFlagArg("pass", "server.commands.npc.runtests.pass.desc")`
- **ctor** `withFlagArg("fail", "server.commands.npc.runtests.fail.desc")`
- **ctor** `withFlagArg("abort", "server.commands.npc.runtests.abort.desc")`

### class `NPCTestData`

```java
static class NPCTestData implements Component<EntityStore> /* */
```

#### Fields

- `NPCTestData data`
- `return data`
- `IntSet failedRoles`  
  _final_
- `IntList flockSizes`  
  _final_
- `int index`  
  _private_
- `IntList npcRoles`  
  _final_
- `UUID targetUUID`  
  _private_

#### Methods / Constructors

- **ctor** `addAll(this.npcRoles)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `NPCTestData> getComponentType()`
- **ctor** `getNpcTestDataComponentType()`
- **method** `new IntArrayList()`
- **method** `new IntArrayList()`
- **method** `new IntOpenHashSet()`
- **method** `new NPCTestData()`

