# server/core/permissions/provider/HytalePermissionsProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/provider/HytalePermissionsProvider.java`

## Types

### class `HytalePermissionsProvider`

```java
final class HytalePermissionsProvider extends BlockingDiskFile /* */ implements PermissionProvider /* */ implements PermissionProvider /* */
```

#### Fields

- `JsonArray asArray`
- `JsonArray asArray`
- `JsonArray asArray`
- `String DEFAULT_GROUP`  
  _final_
- `Set<String> DEFAULT_GROUP_LIST`  
  _final_
- `return DEFAULT_GROUP_LIST`
- `Set<String>> DEFAULT_GROUPS`
- `Set<String>> groupPermissions`
- `JsonObject groups`
- `JsonObject groupsObj`
- `Gson GSON`  
  _final_
- `boolean hasChanges`
- `boolean hasChanges`
- `boolean hasChanges`
- `JsonReader jsonReader`
- `JsonWriter jsonWriter`
- `Set<String> list`
- `Set<String> list`
- `Set<String> list`
- `Set<String> list`
- `String memberName`
- `String memberName`
- `String OP_GROUP`  
  _final_
- `String PERMISSIONS_FILE_PATH`  
  _final_
- `JsonObject root`
- `JsonObject root`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `Set<String> set`
- `throw throwable`
- `throw throwable`
- `JsonObject user`
- `Set<String>> userGroups`
- `Set<String>> userPermissions`
- `JsonObject users`
- `JsonObject usersObj`
- `UUID uuid`

#### Methods / Constructors

- **method** `void addGroupPermissions(@Nonnull String group, @Nonnull Set<String> permissions)`  
  _public_
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **method** `void addUserPermissions(@Nonnull UUID uuid, @Nonnull Set<String> permissions)`  
  _public_
- **method** `void addUserToGroup(@Nonnull UUID uuid, @Nonnull String group)`  
  _public_
- **ctor** `beginObject()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `create()`
- **method** `void create(@Nonnull BufferedWriter fileWriter)`  
  _protected_
- **ctor** `emptySet()`
- **ctor** `emptySet()`
- **ctor** `endObject()`
- **ctor** `forEach(asArray::add)`
- **ctor** `forEach(asArray::add)`
- **ctor** `forEach(asArray::add)`
- **ctor** `get(uuid)`
- **ctor** `get(uuid)`
- **ctor** `get(group)`
- **ctor** `get(group)`
- **ctor** `get(uuid)`
- **ctor** `get(uuid)`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject("users")`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject("groups")`
- **method** `Set<String> getGroupPermissions(@Nonnull String group)`  
  _public_
- **method** `Set<String> getGroupsForUser(@Nonnull UUID uuid)`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `Set<String> getUserPermissions(@Nonnull UUID uuid)`  
  _public_
- **method** `public HytalePermissionsProvider()`
- **ctor** `if(set != null)`
- **ctor** `if(hasChanges)`
- **ctor** `if(set == null)`
- **ctor** `if(set != null)`
- **ctor** `if(hasChanges)`
- **ctor** `if(set == null)`
- **ctor** `if(list != null)`
- **ctor** `if(hasChanges)`
- **ctor** `if(list == null)`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonArray()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `new JsonObject()`
- **method** `new JsonReader(fileReader)`
- **method** `new JsonWriter(fileWriter)`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `of("Default")`
- **ctor** `put(uuid, set)`
- **ctor** `put(uuid, list)`
- **method** `void read(@Nonnull BufferedReader fileReader)`  
  _protected_
- **ctor** `remove(uuid)`
- **ctor** `remove(group)`
- **ctor** `remove(group)`
- **ctor** `remove(uuid)`
- **ctor** `removeAll(permissions)`
- **ctor** `removeAll(permissions)`
- **method** `void removeGroupPermissions(@Nonnull String group, @Nonnull Set<String> permissions)`  
  _public_
- **method** `void removeUserFromGroup(@Nonnull UUID uuid, @Nonnull String group)`  
  _public_
- **method** `void removeUserPermissions(@Nonnull UUID uuid, @Nonnull Set<String> permissions)`  
  _public_
- **ctor** `requireNonNull(asArray)`
- **ctor** `requireNonNull(asArray)`
- **ctor** `requireNonNull(asArray)`
- **ctor** `syncSave()`
- **ctor** `syncSave()`
- **ctor** `syncSave()`
- **ctor** `syncSave()`
- **ctor** `syncSave()`
- **ctor** `syncSave()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unmodifiableSet(set)`
- **ctor** `unmodifiableSet(set)`
- **ctor** `unmodifiableSet(list)`
- **method** `void write(@Nonnull BufferedWriter fileWriter)`  
  _protected_

