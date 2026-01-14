# builtin/buildertools/BuilderToolsPacketHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/BuilderToolsPacketHandler.java`

## Types

### class `BuilderToolsPacketHandler`

```java
public class BuilderToolsPacketHandler implements SubPacketHandler
```

#### Fields

- `ItemStack activeItemStack`
- `BuilderTool.ArgData args`
- `BuilderTool.ArgData args`
- `Axis axis`
- `int blockId`
- `BrushData.Values brushData`
- `BuilderToolsPlugin.BuilderState builderState`
- `BuilderTool builderTool`
- `BuilderTool builderTool`
- `ColorLight colorLight`
- `String command`
- `int entityId`
- `Ref<EntityStore> entityReference`
- `Ref<EntityStore> entityReference`
- `Ref<EntityStore> entityReference`
- `Ref<EntityStore> entityReference`
- `Ref<EntityStore> entityReference`
- `Ref<EntityStore> entityReference`
- `int extrudeDepth`
- `int extrudeRadius`
- `return false`
- `return false`
- `boolean hasBodyOrientation`
- `boolean hasLookOrientation`
- `boolean hasPosition`
- `HeadRotation headRotation`
- `int i`
- `Vector3i initialSelectionMax`
- `Vector3i initialSelectionMin`
- `Interactions interactionsComponent`
- `Vector3i intTriple`
- `int lineDensity`
- `int lineHeight`
- `BlockPattern lineMaterial`
- `BrushOrigin lineOrigin`
- `BrushShape lineShape`
- `int lineSpacing`
- `int lineWallThickness`
- `int lineWidth`
- `HytaleLogger LOGGER`  
  _final_
- `ModelTransform modelTransform`
- `IPacketHandler packetHandler`  
  _final_
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `Vector3d position`
- `PrefabEditSession prefabEditSession`
- `PrefabEditSessionManager prefabEditSessionManager`
- `PropComponent propComponent`
- `PropComponent propComponent`
- `PrototypePlayerBuilderToolSettings prototypeSettings`
- `PrototypePlayerBuilderToolSettings prototypeSettings`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Vector3f rotationOrigin`
- `EntityScaleComponent scaleComponent`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `Store<EntityStore> store`
- `float[] tmx`
- `Matrix4d transformationMatrix`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `assign(tmx[0], tmx[4], tmx[8], tmx[12], tmx[1], tmx[5], tmx[9], tmx[13], tmx[2], tmx[6], tmx[10], tmx[14], tmx[3], tmx[7], tmx[11], tmx[15])`
- **ctor** `assign(modelTransform.position.x, modelTransform.position.y, modelTransform.position.z)`
- **ctor** `assign(modelTransform.lookOrientation.pitch, modelTransform.lookOrientation.yaw, modelTransform.lookOrientation.roll)`
- **ctor** `assign(modelTransform.bodyOrientation.pitch, modelTransform.bodyOrientation.yaw, modelTransform.bodyOrientation.roll)`
- **ctor** `brush()`
- **method** `public BuilderToolsPacketHandler(IPacketHandler packetHandler)`
- **method** `new ColorLight(packet.light.radius, packet.light.red, packet.light.green, packet.light.blue)`
- **method** `new EntityScaleComponent(packet.scale)`
- **ctor** `firstBlock()`
- **ctor** `floor(value + 0.1D)`
- **ctor** `for(int i = 0; i < packet.transformationMatrix.length; i++)`
- **ctor** `forEnclosingClass()`
- **method** `Vector3i fromBlockPosition(@Nonnull BlockPosition position)`  
  _public_
- **ctor** `get("aLineMaterial")`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getActiveBuilderTool(playerComponent)`
- **ctor** `getItemArgData(activeItemStack)`
- **ctor** `getItemInHand()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPlayerRef()`
- **ctor** `getPosition()`
- **ctor** `getPrefabEditSessionManager()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRefFromNetworkId(entityId)`
- **ctor** `getRefFromNetworkId(packet.entityId)`
- **ctor** `getRefFromNetworkId(packet.entityId)`
- **ctor** `getRefFromNetworkId(packet.entityId)`
- **ctor** `getRefFromNetworkId(packet.entityId)`
- **ctor** `getRefFromNetworkId(packet.entityId)`
- **ctor** `getState(playerComponent, playerRef)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **method** `void handle(@Nonnull BuilderToolSetTransformationModeState packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolArgUpdate packet)`  
  _public_
- **method** `void handle(@Nonnull LoadHotbar packet)`  
  _public_
- **method** `void handle(@Nonnull SaveHotbar packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolEntityAction packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolGeneralAction packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSelectionUpdate packet)`  
  _public_
- **method** `void handle(BuilderToolSelectionToolAskForClipboard packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSelectionTransform packet)`  
  _private_
- **method** `void handle(@Nonnull BuilderToolExtrudeAction packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolStackArea packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolRotateClipboard packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolPasteClipboard packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolLineAction packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolOnUseInteraction packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSetEntityTransform packet)`  
  _public_
- **method** `void handle(@Nonnull PrefabUnselectPrefab packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSetEntityScale packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSetEntityPickupEnabled packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSetEntityLight packet)`  
  _public_
- **method** `void handle(@Nonnull BuilderToolSetNPCDebug packet)`  
  _public_
- **method** `boolean hasPermission(@Nonnull Player player)`  
  _static_
- **method** `boolean hasPermission(@Nonnull Player player, @Nonnull String permission)`  
  _static_
- **ctor** `if(entityReference == null)`
- **ctor** `if(entityReference == null)`
- **ctor** `if(modelTransform != null)`
- **ctor** `if(hasPosition)`
- **ctor** `if(hasLookOrientation && headRotation != null)`
- **ctor** `if(hasBodyOrientation)`
- **ctor** `if(hasPosition || hasLookOrientation || hasBodyOrientation)`
- **ctor** `if(prefabEditSession == null)`
- **ctor** `if(entityReference == null)`
- **ctor** `if(scaleComponent == null)`
- **ctor** `if(entityReference == null)`
- **ctor** `if(propComponent == null)`
- **ctor** `if(packet.enabled)`
- **ctor** `if(interactionsComponent == null)`
- **ctor** `if(packet.light == null)`
- **method** `new Interactions()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `onToolArgUpdate(playerRef, playerComponent, packet)`
- **method** `void registerHandlers()`  
  _public_
- **ctor** `registerNoOpHandlers(new int[] { 400, 401, 412, 409, 403, 406, 407, 413, 414, 417 })`
- **method** `new RuntimeException("Unable to process BuilderToolSetTransformationModeState packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolArgUpdate packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process LoadHotbar packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process SaveHotbar packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolEntityAction packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolGeneralAction packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSelectionUpdate packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSelectionToolAskForClipboard packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSelectionTransform packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolExtrudeAction packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolStackArea packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolPasteClipboard packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolPasteClipboard packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolLineAction packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolOnUseInteraction packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSetEntityTransform packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process PrefabUnselectPrefab packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSetEntityScale packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSetEntityPickupEnabled packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSetEntityLight packet. Player ref is invalid!")`
- **method** `new RuntimeException("Unable to process BuilderToolSetNPCDebug packet. Player ref is invalid!")`
- **ctor** `setInSelectionTransformationMode(packet.enabled)`
- **ctor** `setInteractionHint("server.interactionHints.pickup")`
- **ctor** `setInteractionId(InteractionType.Use, "*PickupItem")`
- **ctor** `setScale(packet.scale)`
- **ctor** `setUsingToolsItem(true)`
- **ctor** `setUsingToolsItem(false)`
- **ctor** `switch(packet.action)`
- **ctor** `switch(packet.action)`
- **method** `int toInt(float value)`  
  _public_
- **ctor** `toInt(packet.transformationMatrix[i])`
- **method** `new Vector3f(packet.initialRotationOrigin.x, packet.initialRotationOrigin.y, packet.initialRotationOrigin.z)`
- **method** `new Vector3i(packet.initialSelectionMin.x, packet.initialSelectionMin.y, packet.initialSelectionMin.z)`
- **method** `new Vector3i(packet.initialSelectionMax.x, packet.initialSelectionMax.y, packet.initialSelectionMax.z)`
- **method** `new Vector3i(position.x, position.y, position.z)`

