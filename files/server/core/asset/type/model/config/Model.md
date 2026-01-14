# server/core/asset/type/model/config/Model.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/model/config/Model.java`

## Types

### class `Model`

```java
public class Model implements NetworkSerializable<Model> /* */
```

#### Fields

- `return animationId`
- `ModelAsset.AnimationSet> animationSetMap`
- `ModelAsset.AnimationSet> animationSetMap`
- `ModelAttachment[] attachments`  
  _final_
- `ModelAttachment[] attachments`
- `Box boundingBox`  
  _final_
- `Box boundingBox`
- `Model cached`
- `return cached`
- `SoftReference<Model> cachedPacket`  
  _transient_
- `CameraSettings camera`  
  _final_
- `CameraSettings camera`
- `BuilderCodec<ModelReference> CODEC`  
  _final_
- `Box crouchBoundingBox`  
  _final_
- `float crouchOffset`  
  _final_
- `float crouchOffset`
- `ModelReference DEFAULT_PLAYER_MODEL`  
  _final_
- `DetailBox[]> detailBoxes`
- `DetailBox[]> detailBoxes`
- `float eyeHeight`  
  _final_
- `float eyeHeight`
- `return fallbackId`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `String gradientId`  
  _final_
- `String gradientSet`  
  _final_
- `DetailBox[]> hashMap`
- `int i`
- `int i`
- `int i`
- `int i`
- `return id`
- `ColorLight light`  
  _final_
- `DetailBox[]> map`
- `String model`  
  _final_
- `Model model`
- `Model model1`
- `ModelAsset modelAsset`
- `ModelAsset modelAsset`
- `String modelAssetId`  
  _final_
- `String modelAssetId`  
  _private_
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `return null`
- `return null`
- `return null`
- `AnimationSet> object2ObjectOpenHashMap`
- `Model packet`
- `return packet`
- `ModelParticle[] particles`  
  _final_
- `ModelParticle[] particles`
- `Phobia phobia`  
  _final_
- `String phobiaModelAssetId`  
  _final_
- `PhysicsValues physicsValues`  
  _final_
- `PhysicsValues physicsValues`
- `String> randomAttachmentIds`
- `String> randomAttachmentIds`
- `int result`
- `return result`
- `int result`
- `return result`
- `float scale`  
  _final_
- `float scale`  
  _private_
- `DetailBox[]> scaledDetailBoxes`
- `ModelParticle[] scaledParticules`
- `ModelTrail scaledTrail`
- `ModelTrail[] scaledTrails`
- `boolean staticModel`  
  _private_
- `String texture`  
  _final_
- `ModelReference that`
- `ModelTrail trail`
- `ModelTrail[] trails`  
  _final_
- `ModelTrail[] trails`
- `return true`
- `return true`
- `String UNKNOWN_TEXTURE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Model createRandomScaleModel(@Nonnull ModelAsset modelAsset)`  
  _static_
- **method** `return createScaledModel(modelAsset, 1.0F, null)`
- **method** `return createScaledModel(modelAsset, 1.0F, null, boundingBox)`
- **method** `Model createScaledModel(@Nonnull ModelAsset modelAsset, float scale)`  
  _static_
- **method** `Model createScaledModel(@Nonnull ModelAsset modelAsset, float scale, @Nullable Map<String, String> randomAttachmentIds)`  
  _static_
- **method** `return createScaledModel(modelAsset, scale, randomAttachmentIds, null, false)`
- **method** `Model createScaledModel(@Nonnull ModelAsset modelAsset, float scale, @Nullable Map<String, String> randomAttachmentIds, @Nullable Box overrideBoundingBox)`  
  _static_
- **method** `return createScaledModel(modelAsset, scale, randomAttachmentIds, overrideBoundingBox, false)`
- **method** `Model createScaledModel(@Nonnull ModelAsset modelAsset, float scale, @Nullable Map<String, String> randomAttachmentIds, @Nullable Box overrideBoundingBox, boolean staticModel)`  
  _static_
- **ctor** `createScaledModel(modelAsset, this.scale, this.randomAttachmentIds, null, this.staticModel)`
- **method** `Model createStaticScaledModel(@Nonnull ModelAsset modelAsset, float scale)`  
  _static_
- **ctor** `createUnitScaleModel(modelAsset, this.boundingBox)`
- **method** `Model createUnitScaleModel(@Nonnull ModelAsset modelAsset)`  
  _static_
- **method** `Model createUnitScaleModel(@Nonnull ModelAsset modelAsset, @Nullable Box boundingBox)`  
  _static_
- **ctor** `emptyMap()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.physicsValues, model1.physicsValues)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.randomAttachmentIds, that.randomAttachmentIds)`
- **ctor** `for(int i = 0; i < this.attachments.length; i++)`
- **ctor** `for(int i = 0; i < this.particles.length; i++)`
- **ctor** `for(String animationId : preferenceOrder)`
- **ctor** `for(int i = 0; i < particles.length; i++)`
- **ctor** `for(int i = 0; i < trails.length; i++)`
- **ctor** `get()`
- **method** `ModelAsset.AnimationSet> getAnimationSetMap()`
- **ctor** `getAnimationSetMap()`
- **ctor** `getAsset(this.phobiaModelAssetId)`
- **ctor** `getAsset(this.modelAssetId)`
- **method** `ModelAttachment[] getAttachments()`  
  _public_
- **ctor** `getAttachments(randomAttachmentIds)`
- **method** `Box getBoundingBox(@Nullable MovementStates movementStates)`  
  _public_
- **method** `Box getBoundingBox()`  
  _public_
- **ctor** `getBoundingBox()`
- **method** `CameraSettings getCamera()`  
  _public_
- **ctor** `getCamera()`
- **method** `Box getCrouchBoundingBox()`  
  _public_
- **method** `float getCrouchOffset()`  
  _public_
- **ctor** `getCrouchOffset()`
- **method** `DetailBox[]> getDetailBoxes()`
- **ctor** `getDetailBoxes()`
- **method** `float getEyeHeight()`  
  _public_
- **method** `float getEyeHeight(@Nullable Ref<EntityStore> ref, @Nullable ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return getEyeHeight()`
- **method** `return getEyeHeight()`
- **ctor** `getEyeHeight()`
- **ctor** `getEyeHeight()`
- **method** `String getFirstBoundAnimationId(@Nullable String id, @Nullable String fallbackId)`  
  _public_
- **method** `String getFirstBoundAnimationId(@Nonnull String... preferenceOrder)`  
  _public_
- **method** `String getGradientId()`  
  _public_
- **method** `String getGradientSet()`  
  _public_
- **method** `ColorLight getLight()`  
  _public_
- **method** `String getModel()`  
  _public_
- **method** `String getModelAssetId()`  
  _public_
- **method** `String getModelAssetId()`  
  _public_
- **ctor** `getMovementStates()`
- **method** `ModelParticle[] getParticles()`  
  _public_
- **ctor** `getParticles()`
- **method** `Phobia getPhobia()`  
  _public_
- **method** `String getPhobiaModelAssetId()`  
  _public_
- **method** `PhysicsValues getPhysicsValues()`  
  _public_
- **ctor** `getPhysicsValues()`
- **method** `String> getRandomAttachmentIds()`
- **method** `String> getRandomAttachmentIds()`
- **method** `float getScale()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **method** `ModelTrail[] getTrails()`  
  _public_
- **ctor** `getTrails()`
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.texture != null)`
- **method** `else if(this.model == null)`
- **ctor** `if(this.animationSetMap != null)`
- **ctor** `if(this.attachments != null && this.attachments.length > 0)`
- **ctor** `if(this.particles != null && this.particles.length > 0)`
- **ctor** `if(this.detailBoxes != null)`
- **ctor** `if(this.phobia != Phobia.None && this.phobiaModelAssetId != null)`
- **ctor** `if(modelAsset != null)`
- **ctor** `if(movementStatesComponent == null)`
- **ctor** `if(scale != 1.0F)`
- **ctor** `if(detailBoxes != null)`
- **ctor** `if(camera != null)`
- **ctor** `if(physicsValues != null)`
- **ctor** `if(particles != null)`
- **ctor** `if(trails != null)`
- **ctor** `if(trail.positionOffset != null)`
- **method** `new IllegalArgumentException("Scale must be greater than 0")`
- **method** `boolean isStaticModel()`  
  _public_
- **method** `public Model(String modelAssetId, float scale, Map<String, String> randomAttachmentIds, ModelAttachment[] attachments, @Nullable Box boundingBox, String model, String texture, String gradientSet, String gradientId, float eyeHeight, float crouchOffset, Map<String, ModelAsset.AnimationSet> animationSetMap, CameraSettings camera, ColorLight light, ModelParticle[] particles, ModelTrail[] trails, PhysicsValues physicsValues, Map<String, DetailBox[]> detailBoxes, Phobia phobia, String phobiaModelAssetId)`
- **method** `public Model(@Nonnull Model other)`
- **method** `new Model()`
- **method** `new ModelReference("Player", -1.0F, null, false)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds, boolean staticModel)`
- **method** `protected ModelReference()`
- **method** `new ModelTrail(trail)`
- **method** `new PhysicsValues(physicsValues)`
- **ctor** `replace(".blockymodel", ".png")`
- **ctor** `requireNonNull(modelAsset, "ModelAsset can't be null")`
- **ctor** `scale(scale)`
- **ctor** `scale(scale)`
- **ctor** `scale(scale)`
- **ctor** `scale(scale)`
- **ctor** `this(modelAssetId, scale, randomAttachmentIds, false)`
- **method** `Model toModel()`  
  _public_
- **method** `Model toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket(this.boundingBox)`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `ModelReference toReference()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3f()`

### class `ModelReference`

```java
static class ModelReference
```

#### Fields

- `BuilderCodec<ModelReference> CODEC`  
  _final_
- `ModelReference DEFAULT_PLAYER_MODEL`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `ModelAsset modelAsset`
- `String modelAssetId`  
  _private_
- `return null`
- `String> randomAttachmentIds`
- `int result`
- `return result`
- `float scale`  
  _private_
- `boolean staticModel`  
  _private_
- `ModelReference that`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `createScaledModel(modelAsset, this.scale, this.randomAttachmentIds, null, this.staticModel)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.randomAttachmentIds, that.randomAttachmentIds)`
- **ctor** `getAsset(this.modelAssetId)`
- **method** `String getModelAssetId()`  
  _public_
- **method** `String> getRandomAttachmentIds()`
- **method** `float getScale()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `boolean isStaticModel()`  
  _public_
- **method** `new ModelReference("Player", -1.0F, null, false)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds)`
- **method** `public ModelReference(String modelAssetId, float scale, Map<String, String> randomAttachmentIds, boolean staticModel)`
- **method** `protected ModelReference()`
- **ctor** `this(modelAssetId, scale, randomAttachmentIds, false)`
- **method** `Model toModel()`  
  _public_
- **method** `String toString()`  
  _public_

