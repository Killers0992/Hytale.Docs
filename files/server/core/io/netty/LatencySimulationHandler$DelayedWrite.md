# server/core/io/netty/LatencySimulationHandler$DelayedWrite.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/LatencySimulationHandler$DelayedWrite.java`

## Types

### class `DelayedWrite`

```java
class DelayedWrite extends LatencySimulationHandler.DelayedHandler /* */
```

#### Fields

- `Object msg`  
  _final_
- `ChannelPromise promise`  
  _final_

#### Methods / Constructors

- **method** `public DelayedWrite(ChannelHandlerContext ctx, long executeAtNanos, Object msg, ChannelPromise promise)`
- **method** `void run()`  
  _public_
- **ctor** `super(ctx, executeAtNanos)`
- **ctor** `write(this.msg, this.promise)`

