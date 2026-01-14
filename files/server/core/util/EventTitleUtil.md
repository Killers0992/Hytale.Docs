# server/core/util/EventTitleUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/EventTitleUtil.java`

## Types

### class `EventTitleUtil`

```java
public class EventTitleUtil
```

#### Fields

- `float DEFAULT_DURATION`  
  _final_
- `float DEFAULT_FADE_DURATION`  
  _final_
- `String DEFAULT_ZONE`  
  _final_
- `Iterator<World> iterator`
- `Store<EntityStore> store`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `hideEventTitleFromPlayer(playerRef, fadeOutDuration)`
- **method** `void hideEventTitleFromPlayer(@Nonnull PlayerRef playerRefComponent, float fadeOutDuration)`  
  _static_
- **method** `void hideEventTitleFromWorld(float fadeOutDuration, @Nonnull Store<EntityStore> store)`  
  _static_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `showEventTitleToPlayer(playerRef, primaryTitle, secondaryTitle, isMajor, icon, duration, fadeInDuration, fadeOutDuration)`
- **method** `void showEventTitleToPlayer(@Nonnull PlayerRef playerRefComponent, @Nonnull Message primaryTitle, @Nonnull Message secondaryTitle, boolean isMajor, @Nullable String icon, float duration, float fadeInDuration, float fadeOutDuration)`  
  _static_
- **method** `void showEventTitleToPlayer(@Nonnull PlayerRef playerRefComponent, @Nonnull Message primaryTitle, @Nonnull Message secondaryTitle, boolean isMajor)`  
  _static_
- **ctor** `showEventTitleToPlayer(playerRefComponent, primaryTitle, secondaryTitle, isMajor, null, 4.0F, 1.5F, 1.5F)`
- **method** `void showEventTitleToUniverse(@Nonnull Message primaryTitle, @Nonnull Message secondaryTitle, boolean isMajor, String icon, float duration, float fadeInDuration, float fadeOutDuration)`  
  _static_
- **ctor** `showEventTitleToWorld(primaryTitle, secondaryTitle, isMajor, icon, duration, fadeInDuration, fadeOutDuration, store)`
- **method** `void showEventTitleToWorld(@Nonnull Message primaryTitle, @Nonnull Message secondaryTitle, boolean isMajor, String icon, float duration, float fadeInDuration, float fadeOutDuration, @Nonnull Store<EntityStore> store)`  
  _static_

