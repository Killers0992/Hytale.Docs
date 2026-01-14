# server/core/entity/InteractionChain.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/InteractionChain.java`

## Types

### class `InteractionChain`

```java
public class InteractionChain implements ChainSyncStorage
```

### class `TempChain`

```java
static class TempChain implements ChainSyncStorage /* */
```

#### Fields

- `ForkedChainId baseForkedChainId`
- `ForkedChainId baseId`
- `InteractionChainData chainData`
- `InteractionState clientState`
- `int end`
- `ForkedChainId forkedChainId`
- `return null`
- `TempChain temp`
- `Long2ObjectMap<TempChain> tempForkedChainData`  
  _final_
- `List<InteractionSyncData> tempSyncData`  
  _final_

#### Methods / Constructors

- **ctor** `add(data)`
- **method** `void clearInteractionSyncData(int index)`  
  _public_
- **ctor** `for(; baseId.forkedId != null; baseId = baseId.forkedId)`
- **method** `ForkedChainId getBaseForkedChainId()`  
  _public_
- **method** `InteractionChainData getChainData()`  
  _public_
- **method** `InteractionState getClientState()`  
  _public_
- **method** `InteractionEntry getInteraction(int index)`  
  _public_
- **method** `TempChain getOrCreateTempForkedChain(@Nonnull ForkedChainId chainId)`  
  _public_
- **ctor** `getOrCreateTempForkedChain(baseId)`
- **method** `boolean isSyncDataOutOfOrder(int index)`  
  _public_
- **method** `new Long2ObjectOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `void putInteractionSyncData(int index, InteractionSyncData data)`  
  _public_
- **ctor** `remove(end)`
- **ctor** `set(index, data)`
- **ctor** `setBaseForkedChainId(baseId)`
- **method** `void setBaseForkedChainId(ForkedChainId baseForkedChainId)`  
  _public_
- **ctor** `setChainData(packet.data)`
- **method** `void setChainData(InteractionChainData chainData)`  
  _public_
- **method** `void setClientState(InteractionState state)`  
  _public_
- **ctor** `setForkedChainId(packet.forkedId)`
- **method** `void setForkedChainId(ForkedChainId forkedChainId)`  
  _public_
- **ctor** `sync(ref, temp, packet)`
- **method** `void syncFork(@Nonnull Ref<EntityStore> ref, @Nonnull InteractionManager manager, @Nonnull SyncInteractionChain packet)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `void updateSyncPosition(int index)`  
  _public_
- **ctor** `while(end >= index)`

### class `CallState`

```java
final class CallState extends Record
```

#### Fields

- `int operationCounter`  
  _final_
- `RootInteraction rootInteraction`  
  _final_

#### Methods / Constructors

- **method** `private CallState(RootInteraction rootInteraction, int operationCounter)`
- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `int operationCounter()`  
  _public_
- **method** `RootInteraction rootInteraction()`  
  _public_
- **method** `String toString()`  
  _final_

