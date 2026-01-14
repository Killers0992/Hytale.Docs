# server/core/universe/world/SoundUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/SoundUtil.java`

## Types

### class `SoundUtil`

```java
public class SoundUtil
```

#### Fields

- `float maxDistance`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `PlaySoundEvent3D packet`
- `PlaySoundEvent3D packet`
- `Ref<EntityStore> playerRef`
- `Ref<EntityStore> playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `PlayerRef playerRefComponent`
- `EntityStore> playerSpatialResource`
- `EntityStore> playerSpatialResource`
- `Vector3d position`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `SoundEvent soundEvent`
- `SoundEvent soundEvent`
- `SoundEvent soundEventAsset`
- `Entity sourceEntity`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = results.iterator()`
- **ctor** `getAsset(soundEventIndex)`
- **ctor** `getAsset(soundEventIndex)`
- **ctor** `getAsset(soundEventIndex)`
- **ctor** `getMaxDistance()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void playSoundEvent2d(int soundEventIndex, @Nonnull SoundCategory soundCategory, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent2d(soundEventIndex, soundCategory, 1.0F, 1.0F, componentAccessor)`
- **method** `void playSoundEvent2d(int soundEventIndex, @Nonnull SoundCategory soundCategory, float volumeModifier, float pitchModifier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent2d(@Nonnull Ref<EntityStore> ref, int soundEventIndex, @Nonnull SoundCategory soundCategory, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent2d(ref, soundEventIndex, soundCategory, 1.0F, 1.0F, componentAccessor)`
- **method** `void playSoundEvent2d(@Nonnull Ref<EntityStore> ref, int soundEventIndex, @Nonnull SoundCategory soundCategory, float volumeModifier, float pitchModifier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent2dToPlayer(@Nonnull PlayerRef playerRefComponent, int soundEventIndex, @Nonnull SoundCategory soundCategory)`  
  _static_
- **ctor** `playSoundEvent2dToPlayer(playerRefComponent, soundEventIndex, soundCategory, 1.0F, 1.0F)`
- **method** `void playSoundEvent2dToPlayer(@Nonnull PlayerRef playerRefComponent, int soundEventIndex, @Nonnull SoundCategory soundCategory, float volumeModifier, float pitchModifier)`  
  _static_
- **method** `void playSoundEvent3d(int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3d(soundEventIndex, soundCategory, x, y, z, 1.0F, 1.0F, componentAccessor)`
- **method** `void playSoundEvent3d(int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, float volumeModifier, float pitchModifier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(int soundEventIndex, @Nonnull SoundCategory soundCategory, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, @Nonnull Predicate<Ref<EntityStore>> shouldHear, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3d(soundEventIndex, soundCategory, x, y, z, 1.0F, 1.0F, shouldHear, componentAccessor)`
- **method** `void playSoundEvent3d(int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, float volumeModifier, float pitchModifier, @Nonnull Predicate<Ref<EntityStore>> shouldHear, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(@Nullable Ref<EntityStore> sourceRef, int soundEventIndex, @Nonnull Vector3d pos, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(@Nullable Ref<EntityStore> sourceRef, int soundEventIndex, double x, double y, double z, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3d(sourceRef, soundEventIndex, x, y, z, false, componentAccessor)`
- **method** `void playSoundEvent3d(@Nullable Ref<EntityStore> sourceRef, int soundEventIndex, @Nonnull Vector3d position, boolean ignoreSource, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(@Nullable Ref<EntityStore> sourceRef, int soundEventIndex, double x, double y, double z, boolean ignoreSource, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3d(int soundEventIndex, double x, double y, double z, @Nonnull Predicate<Ref<EntityStore>> shouldHear, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3d(soundEventIndex, SoundCategory.SFX, x, y, z, shouldHear, componentAccessor)`
- **method** `void playSoundEvent3dToPlayer(@Nullable Ref<EntityStore> playerRef, int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3dToPlayer(playerRef, soundEventIndex, soundCategory, x, y, z, 1.0F, 1.0F, componentAccessor)`
- **method** `void playSoundEvent3dToPlayer(@Nullable Ref<EntityStore> playerRef, int soundEventIndex, @Nonnull SoundCategory soundCategory, double x, double y, double z, float volumeModifier, float pitchModifier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void playSoundEvent3dToPlayer(@Nullable Ref<EntityStore> playerRef, int soundEventIndex, @Nonnull SoundCategory soundCategory, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEvent3dToPlayer(playerRef, soundEventIndex, soundCategory, position.x, position.y, position.z, componentAccessor)`
- **method** `void playSoundEventEntity(int soundEventIndex, int networkId, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `playSoundEventEntity(soundEventIndex, networkId, 1.0F, 1.0F, componentAccessor)`
- **method** `void playSoundEventEntity(int soundEventIndex, int networkId, float volumeModifier, float pitchModifier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `new Vector3d(x, y, z)`

