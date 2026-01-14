# server/core/codec/ProtocolCodecs.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/codec/ProtocolCodecs.java`

## Types

### class `ProtocolCodecs`

```java
final class ProtocolCodecs
```

#### Fields

- `EnumCodec<AccumulationMode> ACCUMULATION_MODE_CODEC`  
  _final_
- `EnumCodec<ChangeStatBehaviour> CHANGE_STAT_BEHAVIOUR_CODEC`  
  _final_
- `EnumCodec<ChangeVelocityType> CHANGE_VELOCITY_TYPE_CODEC`  
  _final_
- `ColorCodec COLOR`  
  _final_
- `ColorAlphaCodec COLOR_AlPHA`  
  _final_
- `ArrayCodec<Color> COLOR_ARRAY`  
  _final_
- `BuilderCodec<ColorLight> COLOR_LIGHT`  
  _final_
- `BuilderCodec<ContextMenuItem> CONTEXT_MENU_ITEM`  
  _final_
- `ArrayCodec<ContextMenuItem> CONTEXT_MENU_ITEM_ARRAY`  
  _final_
- `BuilderCodec<Direction> DIRECTION`  
  _final_
- `EnumCodec<EasingType> EASING_TYPE_CODEC`  
  _final_
- `EnumCodec<GameMode> GAMEMODE`  
  _final_
- `EnumCodec<GameMode> GAMEMODE_LEGACY`  
  _final_
- `BuilderCodec<InitialVelocity> INITIAL_VELOCITY`  
  _final_
- `BuilderCodec<IntersectionHighlight> INTERSECTION_HIGHLIGHT`  
  _final_
- `BuilderCodec<ItemAnimation> ITEM_ANIMATION_CODEC`  
  _final_
- `BuilderCodec<MapMarker> MARKER`  
  _final_
- `ArrayCodec<MapMarker> MARKER_ARRAY`  
  _final_
- `BuilderCodec<RailConfig> RAIL_CONFIG_CODEC`  
  _final_
- `BuilderCodec<RailPoint> RAIL_POINT_CODEC`  
  _final_
- `BuilderCodec<Range> RANGE`  
  _final_
- `BuilderCodec<RangeVector2f> RANGE_VECTOR2F`  
  _final_
- `BuilderCodec<RangeVector3f> RANGE_VECTOR3F`  
  _final_
- `BuilderCodec<Rangeb> RANGEB`  
  _final_
- `BuilderCodec<Rangef> RANGEF`  
  _final_
- `BuilderCodec<SavedMovementStates> SAVED_MOVEMENT_STATES`  
  _final_
- `BuilderCodec<Size> SIZE`  
  _final_
- `BuilderCodec<UVMotion> UV_MOTION`  
  _final_
- `Vector3f v`
- `BuilderCodec<Vector2f> VECTOR2F`  
  _final_
- `BuilderCodec<Vector3f> VECTOR3F`  
  _final_

#### Methods / Constructors

- **ctor** `afterDecode(o -> { if (o.normal != null)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `new ColorAlphaCodec()`
- **method** `new ColorCodec()`
- **method** `new EnumCodec(GameMode.class, EnumCodec.EnumStyle.LEGACY)`
- **method** `new EnumCodec(EasingType.class)`
- **ctor** `get(itemAnimation.firstPerson)`
- **ctor** `get(itemAnimation.firstPersonOverride)`
- **ctor** `normalize()`
- **method** `new Vector3f(o.normal.x, o.normal.y, o.normal.z)`

