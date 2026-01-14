# server/core/util/NotificationUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/NotificationUtil.java`

## Types

### class `NotificationUtil`

```java
public class NotificationUtil
```

#### Fields

- `Iterator<World> iterator`
- `Store<EntityStore> store`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `requireNonNull(message, "Notification message can't be null!")`
- **ctor** `requireNonNull(style, "Notification style can't be null!")`
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull Message message, @Nullable Message secondaryMessage, @Nullable String icon, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style)`  
  _static_
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull String message)`  
  _static_
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull Message message, @Nonnull String icon)`  
  _static_
- **ctor** `sendNotification(handler, message, null, icon, null, NotificationStyle.Default)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull Message message, @Nonnull String icon, @Nonnull NotificationStyle notificationStyle)`  
  _static_
- **ctor** `sendNotification(handler, message, null, icon, null, notificationStyle)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull String message, @Nonnull NotificationStyle style)`  
  _static_
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull Message message)`  
  _static_
- **ctor** `sendNotification(handler, message, null, null, null, NotificationStyle.Default)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, NotificationStyle style)`  
  _static_
- **ctor** `sendNotification(handler, message, null, null, null, style)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, @Nonnull String message, @Nonnull String secondaryMessage)`  
  _static_
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage, String icon)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, icon, null, NotificationStyle.Default)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, null, null, NotificationStyle.Default)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage, ItemWithAllMetadata item)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, null, item, NotificationStyle.Default)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, null, null, style)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage, String icon, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, icon, null, style)`
- **method** `void sendNotification(@Nonnull PacketHandler handler, Message message, Message secondaryMessage, ItemWithAllMetadata item, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotification(handler, message, secondaryMessage, null, item, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable String icon, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style)`  
  _static_
- **method** `void sendNotificationToUniverse(@Nonnull String message)`  
  _static_
- **method** `void sendNotificationToUniverse(@Nonnull String message, @Nonnull String secondaryMessage)`  
  _static_
- **method** `void sendNotificationToUniverse(@Nonnull String message, @Nonnull NotificationStyle style)`  
  _static_
- **method** `void sendNotificationToUniverse(@Nonnull Message message)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, null, null, null, NotificationStyle.Default)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, null, null, null, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable String icon, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, null, icon, null, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, null, null, item, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable String icon)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, secondaryMessage, icon, null, NotificationStyle.Default)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable ItemWithAllMetadata item)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, secondaryMessage, null, item, NotificationStyle.Default)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, secondaryMessage, null, null, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable String icon, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, secondaryMessage, icon, null, style)`
- **method** `void sendNotificationToUniverse(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style)`  
  _static_
- **ctor** `sendNotificationToUniverse(message, secondaryMessage, null, item, style)`
- **ctor** `sendNotificationToWorld(message, secondaryMessage, icon, item, style, store)`
- **method** `void sendNotificationToWorld(@Nonnull Message message, @Nullable Message secondaryMessage, @Nullable String icon, @Nullable ItemWithAllMetadata item, @Nonnull NotificationStyle style, @Nonnull Store<EntityStore> store)`  
  _static_

