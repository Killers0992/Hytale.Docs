# server/core/entity/entities/player/hud/HudManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/hud/HudManager.java`

## Types

### class `HudManager`

```java
public class HudManager
```

#### Fields

- `CustomUIHud customHud`  
  _private_
- `Set<HudComponent> DEFAULT_HUD_COMPONENTS`  
  _final_
- `CustomUIHud oldHud`
- `Set<HudComponent> unmodifiableVisibleHudComponents`  
  _final_
- `Set<HudComponent> visibleHudComponents`  
  _final_

#### Methods / Constructors

- **ctor** `addAll(DEFAULT_HUD_COMPONENTS)`
- **ctor** `addAll(this.visibleHudComponents, hudComponents)`
- **ctor** `addAll(hudComponents)`
- **ctor** `addAll(this.visibleHudComponents, hudComponents)`
- **ctor** `addAll(hudComponents)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(HudComponent hudComponent : hudComponents)`
- **method** `CustomUIHud getCustomHud()`  
  _public_
- **ctor** `getCustomHud()`
- **method** `Set<HudComponent> getVisibleHudComponents()`  
  _public_
- **method** `void hideHudComponents(@Nonnull PlayerRef ref, @Nonnull HudComponent... hudComponents)`  
  _public_
- **method** `public HudManager()`
- **method** `public HudManager(@Nonnull HudManager other)`
- **ctor** `if(hud == null)`
- **ctor** `newKeySet()`
- **ctor** `remove(hudComponent)`
- **method** `void resetHud(@Nonnull PlayerRef ref)`  
  _public_
- **method** `void resetUserInterface(@Nonnull PlayerRef ref)`  
  _public_
- **method** `void sendVisibleHudComponents(@Nonnull PacketHandler packetHandler)`  
  _public_
- **method** `void setCustomHud(@Nonnull PlayerRef ref, @Nullable CustomUIHud hud)`  
  _public_
- **ctor** `setCustomHud(ref, null)`
- **method** `void setVisibleHudComponents(@Nonnull PlayerRef ref, HudComponent... hudComponents)`  
  _public_
- **method** `void setVisibleHudComponents(@Nonnull PlayerRef ref, @Nonnull Set<HudComponent> hudComponents)`  
  _public_
- **ctor** `setVisibleHudComponents(ref, DEFAULT_HUD_COMPONENTS)`
- **ctor** `show()`
- **method** `void showHudComponents(@Nonnull PlayerRef ref, HudComponent... hudComponents)`  
  _public_
- **method** `void showHudComponents(@Nonnull PlayerRef ref, @Nonnull Set<HudComponent> hudComponents)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableSet(this.visibleHudComponents)`

