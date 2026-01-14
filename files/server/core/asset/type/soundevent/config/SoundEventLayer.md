# server/core/asset/type/soundevent/config/SoundEventLayer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/soundevent/config/SoundEventLayer.java`

## Types

### class `SoundEventLayer`

```java
public class SoundEventLayer implements NetworkSerializable<SoundEventLayer> /* */
```

#### Fields

- `Codec<SoundEventLayer> CODEC`  
  _final_
- `Codec<RandomSettings> CODEC`  
  _final_
- `RandomSettings DEFAULT`  
  _final_
- `String[] files`  
  _protected_
- `int highestNumberOfChannels`  
  _transient_
- `OggVorbisInfoCache.OggVorbisInfo info`
- `boolean looping`  
  _protected_
- `float maxPitch`  
  _transient_
- `float maxStartOffset`  
  _protected_
- `float maxVolume`  
  _transient_
- `float minPitch`  
  _transient_
- `float minVolume`  
  _transient_
- `SoundEventLayer packet`
- `return packet`
- `int probability`  
  _protected_
- `float probabilityRerollDelay`  
  _protected_
- `RandomSettings randomSettings`  
  _protected_
- `int roundRobinHistorySize`  
  _protected_
- `float startDelay`  
  _protected_
- `float volume`  
  _transient_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `for(String file : layer.files)`
- **method** `String[] getFiles()`  
  _public_
- **method** `int getHighestNumberOfChannels()`  
  _public_
- **method** `float getMaxPitch()`  
  _public_
- **method** `float getMaxStartOffset()`  
  _public_
- **method** `float getMaxVolume()`  
  _public_
- **method** `float getMinPitch()`  
  _public_
- **method** `float getMinVolume()`  
  _public_
- **ctor** `getNow(file)`
- **method** `int getProbability()`  
  _public_
- **method** `float getProbabilityRerollDelay()`  
  _public_
- **method** `RandomSettings getRandomSettings()`  
  _public_
- **method** `int getRoundRobinHistorySize()`  
  _public_
- **method** `float getStartDelay()`  
  _public_
- **method** `float getVolume()`  
  _public_
- **method** `boolean isLooping()`  
  _public_
- **method** `new RandomSettings()`
- **method** `public SoundEventLayer(float volume, float startDelay, boolean looping, int probability, float probabilityRerollDelay, RandomSettings randomSettings, String[] files, int roundRobinHistorySize)`
- **method** `new SoundEventLayer()`
- **method** `protected SoundEventLayer()`
- **method** `new SoundEventLayerRandomSettings()`
- **method** `SoundEventLayer toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `RandomSettings`

```java
static class RandomSettings
```

#### Fields

- `Codec<RandomSettings> CODEC`  
  _final_
- `RandomSettings DEFAULT`  
  _final_
- `float maxPitch`  
  _transient_
- `float maxStartOffset`  
  _protected_
- `float maxVolume`  
  _transient_
- `float minPitch`  
  _transient_
- `float minVolume`  
  _transient_

#### Methods / Constructors

- **ctor** `build()`
- **method** `float getMaxPitch()`  
  _public_
- **method** `float getMaxStartOffset()`  
  _public_
- **method** `float getMaxVolume()`  
  _public_
- **method** `float getMinPitch()`  
  _public_
- **method** `float getMinVolume()`  
  _public_
- **method** `new RandomSettings()`
- **method** `String toString()`  
  _public_

