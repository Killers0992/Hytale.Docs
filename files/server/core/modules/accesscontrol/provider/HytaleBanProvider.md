# server/core/modules/accesscontrol/provider/HytaleBanProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/accesscontrol/provider/HytaleBanProvider.java`

## Types

### class `HytaleBanProvider`

```java
public class HytaleBanProvider extends BlockingDiskFile /* */ implements AccessProvider /* */ implements AccessProvider /* */
```

#### Fields

- `JsonArray array`
- `Ban ban`
- `Ban ban`
- `Ban> bans`
- `JsonObject jsonObject`
- `JsonWriter jsonWriter`
- `boolean modified`
- `return modified`
- `throw throwable`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `booleanValue()`
- **ctor** `catch(Exception ex)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `containsKey(uuid)`
- **method** `void create(@Nonnull BufferedWriter fileWriter)`  
  _protected_
- **ctor** `endArray()`
- **ctor** `forEach(entry -> { /* */ JsonObject jsonObject = entry.getAsJsonObject()`
- **ctor** `get(uuid)`
- **method** `CompletableFuture<Optional<String>> getDisconnectReason(UUID uuid)`  
  _public_
- **ctor** `getDisconnectReason(uuid)`
- **method** `boolean hasBan(UUID uuid)`  
  _public_
- **method** `public HytaleBanProvider()`
- **ctor** `if(ban != null)`
- **ctor** `if(modified)`
- **method** `new JsonArray()`
- **method** `new JsonWriter(fileWriter)`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `boolean modify(@Nonnull Function<Map<UUID, Ban>, Boolean> function)`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `void read(@Nonnull BufferedReader fileReader)`  
  _protected_
- **ctor** `remove(uuid)`
- **method** `new RuntimeException("Failed to parse ban!", ex)`
- **ctor** `syncSave()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `void write(@Nonnull BufferedWriter fileWriter)`  
  _protected_

