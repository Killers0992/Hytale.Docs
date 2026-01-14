# server/core/permissions/provider/PermissionProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/permissions/provider/PermissionProvider.java`
- **Package:** `com.hypixel.hytale.server.core.permissions.provider`

## Imports

- `java.util.Set`
- `java.util.UUID`
- `javax.annotation.Nonnull`

## Types

### interface `PermissionProvider`

```java
public interface PermissionProvider
```

#### Methods / Constructors

- **method** `void addGroupPermissions(@Nonnull String paramString, @Nonnull Set<String> paramSet)`
- **method** `void addUserPermissions(@Nonnull UUID paramUUID, @Nonnull Set<String> paramSet)`
- **method** `void addUserToGroup(@Nonnull UUID paramUUID, @Nonnull String paramString)`
- **method** `Set<String> getGroupPermissions(@Nonnull String paramString)`
- **method** `Set<String> getGroupsForUser(@Nonnull UUID paramUUID)`
- **method** `String getName()`
- **method** `Set<String> getUserPermissions(@Nonnull UUID paramUUID)`
- **method** `void removeGroupPermissions(@Nonnull String paramString, @Nonnull Set<String> paramSet)`
- **method** `void removeUserFromGroup(@Nonnull UUID paramUUID, @Nonnull String paramString)`
- **method** `void removeUserPermissions(@Nonnull UUID paramUUID, @Nonnull Set<String> paramSet)`

