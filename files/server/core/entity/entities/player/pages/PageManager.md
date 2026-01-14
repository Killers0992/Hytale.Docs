# server/core/entity/entities/player/pages/PageManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/pages/PageManager.java`

## Types

### class `PageManager`

```java
public class PageManager
```

#### Fields

- `UICommandBuilder commandBuilder`
- `CustomUIPage customPage`  
  _private_
- `AtomicInteger customPageRequiredAcknowledgments`  
  _final_
- `UIEventBuilder eventBuilder`
- `return false`
- `return false`
- `return false`
- `return false`
- `PlayerRef playerRef`  
  _private_
- `return true`
- `return true`
- `WindowManager windowManager`  
  _private_
- `List<OpenWindow> windowPackets`
- `List<OpenWindow> windowPackets`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **ctor** `build(ref, commandBuilder, eventBuilder, store)`
- **method** `void clearCustomPageAcknowledgements()`  
  _public_
- **ctor** `for(OpenWindow packet : windowPackets)`
- **ctor** `for(OpenWindow packet : windowPackets)`
- **method** `CustomUIPage getCustomPage()`  
  _public_
- **ctor** `handleDataEvent(ref, store, event.data)`
- **method** `void handleEvent(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull CustomPageEvent event)`  
  _public_
- **ctor** `if(this.customPage != null)`
- **ctor** `if(this.customPage != null)`
- **method** `new IllegalArgumentException("Client sent unexpected acknowledgement")`
- **ctor** `incrementAndGet()`
- **ctor** `incrementAndGet()`
- **ctor** `incrementAndGet()`
- **method** `void init(@Nonnull PlayerRef playerRef, @Nonnull WindowManager windowManager)`  
  _public_
- **ctor** `onDismiss(ref, store)`
- **ctor** `onDismiss(ref, store)`
- **method** `void openCustomPage(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull CustomUIPage page)`  
  _public_
- **ctor** `openCustomPage(ref, store, page)`
- **method** `boolean openCustomPageWithWindows(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull CustomUIPage page, @Nonnull Window... windows)`  
  _public_
- **ctor** `openWindows(windows)`
- **ctor** `openWindows(windows)`
- **ctor** `set(0)`
- **method** `void setPage(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Page page)`  
  _public_
- **ctor** `setPage(ref, store, page, false)`
- **method** `void setPage(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Page page, boolean canCloseThroughInteraction)`  
  _public_
- **ctor** `setPage(ref, store, page, canCloseThroughInteraction)`
- **method** `boolean setPageWithWindows(@Nonnull Ref<EntityStore> ref, @Nonnull Store<EntityStore> store, @Nonnull Page page, boolean canCloseThroughInteraction, @Nonnull Window... windows)`  
  _public_
- **ctor** `switch(event.type)`
- **method** `new UICommandBuilder()`
- **method** `new UIEventBuilder()`
- **method** `void updateCustomPage(@Nonnull CustomPage page)`  
  _public_

