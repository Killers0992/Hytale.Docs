# server/npc/role/support/DebugSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/DebugSupport.java`

## Types

### class `DebugSupport`

```java
public class DebugSupport
```

#### Fields

- `RoleDebugDisplay debugDisplay`  
  _protected_
- `EnumSet<RoleDebugFlags> debugFlags`  
  _protected_
- `boolean debugMotionSteering`  
  _protected_
- `boolean debugRoleSteering`  
  _protected_
- `String displayCustomString`  
  _protected_
- `String displayPathfinderString`  
  _protected_
- `return false`
- `Sensor lastFailingSensor`  
  _protected_
- `NPCEntity parent`  
  _final_
- `String ret`
- `return ret`
- `String ret`
- `return ret`
- `boolean traceFail`  
  _protected_
- `boolean traceSensorFails`  
  _protected_
- `boolean traceSuccess`  
  _protected_
- `return true`

#### Methods / Constructors

- **ctor** `activate()`
- **method** `void activate()`  
  _public_
- **ctor** `contains(flag)`
- **ctor** `create(this.debugFlags)`
- **method** `public DebugSupport(NPCEntity parent, @Nonnull BuilderRole builder)`
- **ctor** `for(RoleDebugFlags d : flags)`
- **method** `RoleDebugDisplay getDebugDisplay()`  
  _public_
- **ctor** `getDebugFlags()`
- **method** `EnumSet<RoleDebugFlags> getDebugFlags()`  
  _public_
- **method** `Sensor getLastFailingSensor()`  
  _public_
- **method** `boolean isAnyDebugFlagSet(@Nonnull EnumSet<RoleDebugFlags> flags)`  
  _public_
- **method** `boolean isDebugFlagSet(RoleDebugFlags flag)`  
  _public_
- **ctor** `isDebugFlagSet(RoleDebugFlags.SteeringRole)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.MotionControllerSteer)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.TraceFail)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.TraceSuccess)`
- **ctor** `isDebugFlagSet(RoleDebugFlags.TraceSensorFailures)`
- **method** `boolean isDebugMotionSteering()`  
  _public_
- **method** `boolean isDebugRoleSteering()`  
  _public_
- **method** `boolean isTraceFail()`  
  _public_
- **method** `boolean isTraceSensorFails()`  
  _public_
- **method** `boolean isTraceSuccess()`  
  _public_
- **method** `String pollDisplayCustomString()`  
  _public_
- **method** `String pollDisplayPathfinderString()`  
  _public_
- **method** `void setDebugFlags(EnumSet<RoleDebugFlags> debugFlags)`  
  _public_
- **method** `void setDisplayCustomString(String displayCustomString)`  
  _public_
- **method** `void setDisplayPathfinderString(String displayPathfinderString)`  
  _public_
- **method** `void setLastFailingSensor(Sensor sensor)`  
  _public_

