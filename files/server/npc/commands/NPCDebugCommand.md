# server/npc/commands/NPCDebugCommand.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/commands/NPCDebugCommand.java`

## Types

### class `NPCDebugCommand`

```java
public class NPCDebugCommand extends AbstractCommandCollection /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> enumSet`
- `String flags`
- `EnumSet<RoleDebugFlags> flags`
- `EnumSet<RoleDebugFlags> flags`
- `String flags`
- `String flags`
- `RequiredArg<String> flagsArg`  
  _final_
- `RequiredArg<String> flagsArg`  
  _final_
- `String flagsString`
- `String flagsString`
- `String flagString`
- `Message message`
- `EnumSet<RoleDebugFlags> newFlags`
- `return newFlags`
- `EnumSet<RoleDebugFlags> newFlags`
- `return null`
- `return null`
- `return null`
- `return null`
- `OptionalArg<String> presetArg`  
  _final_
- `String presetName`
- `String presets`

#### Methods / Constructors

- **ctor** `add(flag)`
- **method** `public ClearCommand()`
- **ctor** `clone()`
- **method** `public DefaultsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `CompletableFuture<Void> execute(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `for(RoleDebugFlags flag : argFlags)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **ctor** `get(context)`
- **method** `StringBuilder getListOfFlags(@Nonnull EnumSet<RoleDebugFlags> flags)`  
  _static_
- **ctor** `getPreset(presetName)`
- **ctor** `if(newFlags == null)`
- **method** `void modifyFlags(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull Ref<EntityStore> ref, @Nonnull EnumSet<RoleDebugFlags> flags, @Nonnull BiFunction<EnumSet<RoleDebugFlags>, EnumSet<RoleDebugFlags>, EnumSet<RoleDebugFlags>> flagsModifier, @Nonnull Store<EntityStore> store)`  
  _static_
- **method** `public NPCDebugCommand()`
- **ctor** `param("presets", presets)`
- **method** `public PresetsCommand()`
- **ctor** `printNewFlags(npc, context, newFlags)`
- **method** `void printNewFlags(@Nonnull NPCEntity npc, @Nonnull CommandContext context, @Nonnull EnumSet<RoleDebugFlags> newFlags)`  
  _static_
- **ctor** `remove(flag)`
- **ctor** `safeSetRoleDebugFlags(npc, ref, newFlags, store)`
- **method** `void safeSetRoleDebugFlags(@Nonnull NPCEntity npc, @Nonnull Ref<EntityStore> ref, @Nonnull EnumSet<RoleDebugFlags> flags, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `sendMessage(message)`
- **method** `public SetCommand()`
- **ctor** `setRoleDebugFlags(flags)`
- **method** `public ShowCommand()`
- **ctor** `super("debug", "server.commands.npc.debug.desc")`
- **ctor** `super("show", "server.commands.npc.debug.show.desc")`
- **ctor** `super("set", "server.commands.npc.debug.set.desc")`
- **ctor** `super("toggle", "server.commands.npc.debug.toggle.desc")`
- **ctor** `super("defaults", "server.commands.npc.debug.defaults.desc")`
- **ctor** `super("clear", "server.commands.npc.debug.clear.desc")`
- **ctor** `super("presets", "server.commands.npc.debug.presets.desc")`
- **method** `public ToggleCommand()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `toString()`

### class `ShowCommand`

```java
static class ShowCommand extends NPCMultiSelectCommandBase /* */
```

#### Fields

- `String flags`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **method** `public ShowCommand()`
- **ctor** `super("show", "server.commands.npc.debug.show.desc")`
- **ctor** `toString()`

### class `SetCommand`

```java
static class SetCommand extends NPCMultiSelectCommandBase /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> flags`
- `RequiredArg<String> flagsArg`  
  _final_
- `String flagsString`

#### Methods / Constructors

- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `get(context)`
- **method** `public SetCommand()`
- **ctor** `super("set", "server.commands.npc.debug.set.desc")`

### class `ToggleCommand`

```java
static class ToggleCommand extends NPCMultiSelectCommandBase /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> flags`
- `RequiredArg<String> flagsArg`  
  _final_
- `String flagsString`
- `EnumSet<RoleDebugFlags> newFlags`
- `return newFlags`
- `return null`

#### Methods / Constructors

- **ctor** `add(flag)`
- **ctor** `clone()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `for(RoleDebugFlags flag : argFlags)`
- **ctor** `get(context)`
- **ctor** `remove(flag)`
- **ctor** `super("toggle", "server.commands.npc.debug.toggle.desc")`
- **method** `public ToggleCommand()`

### class `DefaultsCommand`

```java
static class DefaultsCommand extends NPCMultiSelectCommandBase /* */
```

#### Methods / Constructors

- **method** `public DefaultsCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `super("defaults", "server.commands.npc.debug.defaults.desc")`

### class `ClearCommand`

```java
static class ClearCommand extends NPCMultiSelectCommandBase /* */
```

#### Methods / Constructors

- **method** `public ClearCommand()`
- **method** `void execute(@Nonnull CommandContext context, @Nonnull NPCEntity npc, @Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull Ref<EntityStore> ref)`  
  _protected_
- **ctor** `super("clear", "server.commands.npc.debug.clear.desc")`

### class `PresetsCommand`

```java
static class PresetsCommand extends AbstractCommand /* */
```

#### Fields

- `EnumSet<RoleDebugFlags> enumSet`
- `String flags`
- `String flagString`
- `Message message`
- `return null`
- `return null`
- `return null`
- `OptionalArg<String> presetArg`  
  _final_
- `String presetName`
- `String presets`

#### Methods / Constructors

- **method** `CompletableFuture<Void> execute(@Nonnull CommandContext context)`  
  _protected_
- **ctor** `get(context)`
- **ctor** `getPreset(presetName)`
- **ctor** `param("presets", presets)`
- **method** `public PresetsCommand()`
- **ctor** `sendMessage(message)`
- **ctor** `super("presets", "server.commands.npc.debug.presets.desc")`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `toString()`

