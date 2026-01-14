# server/core/receiver/IEventTitleReceiver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/receiver/IEventTitleReceiver.java`

## Types

### interface `IEventTitleReceiver`

```java
public interface IEventTitleReceiver
```

#### Fields

- `float DEFAULT_DURATION`  
  _final_
- `float DEFAULT_FADE_DURATION`  
  _final_

#### Methods / Constructors

- **method** `void hideEventTitle()`  
  _default_
- **ctor** `hideEventTitle(1.5F)`
- **method** `void hideEventTitle(float paramFloat)`
- **method** `void showEventTitle(Message primaryTitle, Message secondaryTitle, boolean isMajor, String icon)`  
  _default_
- **ctor** `showEventTitle(primaryTitle, secondaryTitle, isMajor, icon, 4.0F)`
- **method** `void showEventTitle(Message primaryTitle, Message secondaryTitle, boolean isMajor, String icon, float duration)`  
  _default_
- **ctor** `showEventTitle(primaryTitle, secondaryTitle, isMajor, icon, duration, 1.5F, 1.5F)`
- **method** `void showEventTitle(Message paramMessage1, Message paramMessage2, boolean paramBoolean, String paramString, float paramFloat1, float paramFloat2, float paramFloat3)`

