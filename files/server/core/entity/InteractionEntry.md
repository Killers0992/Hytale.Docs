# server/core/entity/InteractionEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/InteractionEntry.java`

## Types

### class `InteractionEntry`

```java
public class InteractionEntry
```

#### Fields

- `InteractionSyncData clientState`  
  _private_
- `HytaleLogger.Api ctx`
- `boolean desynced`  
  _private_
- `long diff`
- `return false`
- `boolean flag`
- `return flag`
- `boolean flag`
- `return flag`
- `int hashCode`
- `return hashCode`
- `int index`  
  _final_
- `String info`
- `Operation innerOp`
- `Interaction interaction`
- `HytaleLogger LOGGER`  
  _final_
- `DynamicMetaStore<Interaction> metaStore`  
  _final_
- `Operation op`
- `float progress`
- `RootInteraction root`
- `InteractionSyncData serverData`
- `InteractionSyncData serverState`  
  _final_
- `boolean shouldSendInitial`  
  _private_
- `InteractionSyncData simulationState`  
  _private_
- `long simulationTimestamp`  
  _private_
- `long timestamp`  
  _private_
- `long timestamp`
- `return true`
- `boolean useSimulationState`  
  _private_
- `long waitingForClientFinished`  
  _private_
- `long waitingForServerFinished`  
  _private_
- `long waitingForSyncData`  
  _private_

#### Methods / Constructors

- **ctor** `at(Level.WARNING)`
- **method** `boolean consumeDesyncFlag()`  
  _public_
- **method** `boolean consumeSendInitial()`  
  _public_
- **method** `void flagDesync()`  
  _public_
- **ctor** `forEnclosingClass()`
- **ctor** `getAsset(this.serverState.rootInteraction)`
- **method** `InteractionSyncData getClientState()`  
  _public_
- **method** `int getIndex()`  
  _public_
- **ctor** `getInnerOperation()`
- **method** `DynamicMetaStore<Interaction> getMetaStore()`  
  _public_
- **method** `int getNextForkId()`  
  _public_
- **ctor** `getOperation(this.serverState.operationCounter)`
- **method** `int getServerDataHashCode()`  
  _public_
- **ctor** `getServerState()`
- **method** `InteractionSyncData getServerState()`  
  _public_
- **method** `InteractionSyncData getSimulationState()`  
  _public_
- **method** `InteractionSyncData getState()`  
  _public_
- **ctor** `getState()`
- **method** `float getTimeInSeconds(long tickTime)`  
  _public_
- **ctor** `getTimestamp()`
- **method** `long getTimestamp()`  
  _public_
- **method** `long getWaitingForClientFinished()`  
  _public_
- **method** `long getWaitingForServerFinished()`  
  _public_
- **method** `long getWaitingForSyncData()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `if(this.useSimulationState)`
- **ctor** `if(this.simulationState == null)`
- **ctor** `if(innerOp instanceof Interaction)`
- **method** `public InteractionEntry(int index, int counter, int rootInteraction)`
- **method** `new InteractionSyncData()`
- **method** `new InteractionSyncData()`
- **method** `boolean isUseSimulationState()`  
  _public_
- **method** `int nextForkId()`  
  _public_
- **method** `boolean setClientState(@Nullable InteractionSyncData clientState)`  
  _public_
- **method** `void setTimestamp(long timestamp, float shift)`  
  _public_
- **method** `void setUseSimulationState(boolean useSimulationState)`  
  _public_
- **method** `void setWaitingForClientFinished(long waitingForClientFinished)`  
  _public_
- **method** `void setWaitingForServerFinished(long waitingForServerFinished)`  
  _public_
- **method** `void setWaitingForSyncData(long waitingForSyncData)`  
  _public_
- **method** `String toString()`  
  _public_

