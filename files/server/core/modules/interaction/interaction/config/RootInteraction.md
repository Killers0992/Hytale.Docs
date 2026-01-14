# server/core/modules/interaction/interaction/config/RootInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/RootInteraction.java`

## Types

### class `RootInteraction`

```java
public class RootInteraction implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, RootInteraction>>, NetworkSerializable<RootInteraction> /* */
```

#### Fields

- `RootInteraction>> ASSET_STORE`
- `return ASSET_STORE`
- `RootInteraction> assetMap`
- `OperationsBuilder builder`
- `?> CHILD_ASSET_CODEC`
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `String>> CHILD_ASSET_CODEC_MAP`
- `float clickQueuingTimeout`  
  _protected_
- `RootInteraction> CODEC`
- `InteractionCooldown cooldown`  
  _protected_
- `BuilderCodec<InteractionCooldown> COOLDOWN_CODEC`  
  _final_
- `AssetExtraInfo.Data data`  
  _protected_
- `int i`
- `String id`  
  _protected_
- `int index`
- `Interaction inter`
- `Interaction interaction`
- `int interactionId`
- `return interactionId`
- `String[] interactionIds`  
  _protected_
- `boolean needsRemoteSync`  
  _protected_
- `boolean needsSyncRemote`
- `return null`
- `Operation[] operations`  
  _protected_
- `RootInteraction packet`
- `return packet`
- `boolean requireNewClick`  
  _protected_
- `InteractionRules rules`  
  _protected_
- `RootInteractionSettings> settings`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **method** `void build(@Nonnull Set<String> modifiedInteractions)`  
  _public_
- **ctor** `build()`
- **method** `void build()`  
  _public_
- **ctor** `build()`
- **ctor** `compile(builder)`
- **ctor** `Data(RootInteraction.class, id, null)`
- **ctor** `Data(RootInteraction.class, id, null)`
- **ctor** `emptyMap()`
- **ctor** `for(String interactionId : this.interactionIds)`
- **ctor** `for(Operation op : this.operations)`
- **ctor** `for(int i = 0; i < this.interactionIds.length; i++)`
- **ctor** `getAsset(interactionId)`
- **method** `RootInteraction> getAssetMap()`
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `RootInteraction>> getAssetStore()`
- **ctor** `getAssetStore(RootInteraction.class)`
- **method** `float getClickQueuingTimeout()`  
  _public_
- **method** `InteractionCooldown getCooldown()`  
  _public_
- **method** `AssetExtraInfo.Data getData()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(id)`
- **ctor** `getIndex(id)`
- **ctor** `getInnerOperation()`
- **ctor** `getInteractionIdOrUnknown(this.interactionIds[i])`
- **method** `String[] getInteractionIds()`  
  _public_
- **method** `Operation getOperation(int index)`  
  _public_
- **method** `int getOperationMax()`  
  _public_
- **method** `int getRootInteractionIdOrUnknown(@Nullable String id)`  
  _static_
- **method** `RootInteraction getRootInteractionOrUnknown(@Nonnull String id)`  
  _static_
- **method** `InteractionRules getRules()`  
  _public_
- **method** `RootInteractionSettings> getSettings()`
- **ctor** `if(this.operations == null)`
- **ctor** `if(interaction != null)`
- **ctor** `if(op instanceof Interaction)`
- **ctor** `if(this.data != null)`
- **ctor** `if(interactionId == Integer.MIN_VALUE)`
- **method** `new IllegalArgumentException("Unknown key! " + id)`
- **ctor** `log("Missing root interaction %s", id)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `needsRemoteSync()`
- **method** `new OperationsBuilder()`
- **method** `boolean resetCooldownOnStart()`  
  _public_
- **ctor** `return(this.cooldown == null || !this.cooldown.skipCooldownReset)`
- **method** `public RootInteraction(@Nonnull String id, @Nonnull String... interactionIds)`
- **method** `public RootInteraction(@Nonnull String id, @Nullable InteractionCooldown cooldown, @Nonnull String... interactionIds)`
- **method** `new RootInteraction()`
- **method** `public RootInteraction()`
- **ctor** `toIntArray()`
- **method** `RootInteraction toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

