# server/core/asset/type/model/config/ModelAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/ModelAsset.java`

## Types

### class `ModelAsset`

```java
public class ModelAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ModelAsset>> /* */
```

#### Fields

- `String animation`  
  _protected_
- `ModelAsset.Animation[] animations`  
  _protected_
- `AnimationSet> animationSetMap`
- `ModelAsset>> ASSET_STORE`
- `return ASSET_STORE`
- `ModelAttachment attachment`
- `String attachmentId`
- `ModelAttachment> attachmentSet`
- `String attachmentSetId`
- `float blendingDuration`  
  _protected_
- `Box boundingBox`  
  _protected_
- `WeightedMap.Builder<String> builder`
- `CameraSettings camera`  
  _protected_
- `ModelAsset> CODEC`
- `BuilderCodec<AnimationSet> CODEC`  
  _final_
- `BuilderCodec<Animation> CODEC`  
  _final_
- `float crouchOffset`  
  _protected_
- `ModelAsset DEBUG`  
  _final_
- `Rangef DEFAULT_NEXT_ANIMATION_DELAY`  
  _final_
- `ModelAttachment[] defaultAttachments`  
  _protected_
- `DetailBox[]> detailBoxes`
- `AssetExtraInfo.Data extraData`  
  _protected_
- `float eyeHeight`  
  _protected_
- `int[] footstepIntervals`  
  _protected_
- `String gradientId`  
  _protected_
- `String gradientSet`  
  _protected_
- `String icon`  
  _protected_
- `AssetIconProperties iconProperties`  
  _protected_
- `String id`  
  _protected_
- `ColorLight light`  
  _protected_
- `boolean looping`  
  _protected_
- `float maxScale`  
  _protected_
- `float minScale`  
  _protected_
- `String model`  
  _protected_
- `ArrayCodec<ModelTrail> MODEL_TRAIL_ARRAY_CODEC`  
  _final_
- `BuilderCodec<ModelTrail> MODEL_TRAIL_CODEC`  
  _final_
- `Rangef nextAnimationDelay`  
  _protected_
- `return null`
- `IWeightedMap> object2ObjectOpenHashMap`
- `String> object2ObjectOpenHashMap`
- `ObjectArrayList<ModelAttachment> objectArrayList`
- `com.hypixel.hytale.protocol.AnimationSet packet`
- `return packet`
- `com.hypixel.hytale.protocol.Animation packet`
- `return packet`
- `ModelParticle[] particles`  
  _protected_
- `int passiveLoopCount`  
  _protected_
- `Phobia phobia`  
  _protected_
- `String phobiaModelAssetId`  
  _protected_
- `PhysicsValues physicsValues`  
  _protected_
- `ThreadLocalRandom random`
- `ModelAttachment>> randomAttachmentSets`
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `float speed`  
  _protected_
- `String texture`  
  _protected_
- `ModelTrail[] trails`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `float weight`  
  _protected_
- `IWeightedMap<String>> weightedRandomAttachmentSets`

#### Methods / Constructors

- **ctor** `add(attachment)`
- **method** `public Animation(String id, String animation, float speed, float blendingDuration, boolean looping, float weight, int[] footstepIntervals, String soundEventId)`
- **ctor** `Animation()`
- **method** `protected Animation()`
- **method** `public AnimationSet(ModelAsset.Animation[] animations, Rangef nextAnimationDelay)`
- **ctor** `AnimationSet()`
- **method** `public AnimationSet()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `current()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **method** `String> generateRandomAttachmentIds()`
- **method** `float generateRandomScale()`  
  _public_
- **ctor** `get(random)`
- **method** `String getAnimation()`  
  _public_
- **method** `ModelAsset.Animation[] getAnimations()`  
  _public_
- **method** `AnimationSet> getAnimationSetMap()`
- **method** `ModelAsset> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ModelAsset>> getAssetStore()`
- **ctor** `getAssetStore(ModelAsset.class)`
- **method** `ModelAttachment[] getAttachments(@Nullable Map<String, String> randomAttachmentIds)`  
  _public_
- **method** `float getBlendingDuration()`  
  _public_
- **method** `Box getBoundingBox()`  
  _public_
- **method** `CameraSettings getCamera()`  
  _public_
- **method** `float getCrouchOffset()`  
  _public_
- **method** `ModelAttachment[] getDefaultAttachments()`  
  _public_
- **method** `DetailBox[]> getDetailBoxes()`
- **method** `float getEyeHeight()`  
  _public_
- **method** `String getGradientId()`  
  _public_
- **method** `String getGradientSet()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `AssetIconProperties getIconProperties()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.soundEventId)`
- **ctor** `getKey()`
- **method** `ColorLight getLight()`  
  _public_
- **method** `float getMaxScale()`  
  _public_
- **method** `float getMinScale()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `Rangef getNextAnimationDelay()`  
  _public_
- **method** `ModelParticle[] getParticles()`  
  _public_
- **method** `Phobia getPhobia()`  
  _public_
- **method** `String getPhobiaModelAssetId()`  
  _public_
- **method** `PhysicsValues getPhysicsValues()`  
  _public_
- **method** `ModelAttachment>> getRandomAttachmentSets()`
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **method** `float getSpeed()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `ModelTrail[] getTrails()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.defaultAttachments != null)`
- **ctor** `if(this.soundEventId != null)`
- **method** `boolean isLooping()`  
  _public_
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `new PhysicsValues(68.0D, 0.5D, false)`
- **method** `void processConfig()`  
  _protected_
- **ctor** `put(attachmentSetId, attachmentId)`
- **ctor** `randomFloat(this.minScale, this.maxScale)`
- **method** `new Rangef(2.0F, 10.0F)`
- **ctor** `toArray(x$0 -> new ModelAttachment[x$0])`
- **method** `com.hypixel.hytale.protocol.AnimationSet toPacket(String id)`  
  _public_
- **method** `com.hypixel.hytale.protocol.Animation toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### Enum `used`

```java
Enum used
```

#### Fields

- `WeightedMap.Builder<String> builder`
- `IWeightedMap> object2ObjectOpenHashMap`

#### Methods / Constructors

- **method** `new Object2ObjectOpenHashMap()`

### class `AnimationSet`

```java
static class AnimationSet
```

#### Fields

- `ModelAsset.Animation[] animations`  
  _protected_
- `BuilderCodec<AnimationSet> CODEC`  
  _final_
- `Rangef DEFAULT_NEXT_ANIMATION_DELAY`  
  _final_
- `Rangef nextAnimationDelay`  
  _protected_
- `com.hypixel.hytale.protocol.AnimationSet packet`
- `return packet`

#### Methods / Constructors

- **method** `public AnimationSet(ModelAsset.Animation[] animations, Rangef nextAnimationDelay)`
- **ctor** `AnimationSet()`
- **method** `public AnimationSet()`
- **ctor** `build()`
- **method** `ModelAsset.Animation[] getAnimations()`  
  _public_
- **method** `Rangef getNextAnimationDelay()`  
  _public_
- **method** `new Rangef(2.0F, 10.0F)`
- **method** `com.hypixel.hytale.protocol.AnimationSet toPacket(String id)`  
  _public_
- **method** `String toString()`  
  _public_

### class `Animation`

```java
static class Animation
```

#### Fields

- `String animation`  
  _protected_
- `float blendingDuration`  
  _protected_
- `BuilderCodec<Animation> CODEC`  
  _final_
- `int[] footstepIntervals`  
  _protected_
- `boolean looping`  
  _protected_
- `com.hypixel.hytale.protocol.Animation packet`
- `return packet`
- `int passiveLoopCount`  
  _protected_
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_
- `float speed`  
  _protected_
- `float weight`  
  _protected_

#### Methods / Constructors

- **method** `public Animation(String id, String animation, float speed, float blendingDuration, boolean looping, float weight, int[] footstepIntervals, String soundEventId)`
- **ctor** `Animation()`
- **method** `protected Animation()`
- **ctor** `build()`
- **method** `String getAnimation()`  
  _public_
- **method** `float getBlendingDuration()`  
  _public_
- **ctor** `getIndex(this.soundEventId)`
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **method** `float getSpeed()`  
  _public_
- **method** `double getWeight()`  
  _public_
- **ctor** `if(this.soundEventId != null)`
- **method** `boolean isLooping()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `com.hypixel.hytale.protocol.Animation toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

