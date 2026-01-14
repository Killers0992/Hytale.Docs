# server/core/io/netty/RateLimitHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/io/netty/RateLimitHandler.java`

## Types

### class `RateLimitHandler`

```java
public class RateLimitHandler extends ChannelInboundHandlerAdapter /* */
```

#### Fields

- `long elapsedNanos`
- `long lastRefillTime`  
  _private_
- `HytaleLogger LOGGER`  
  _final_
- `int maxTokens`  
  _final_
- `long now`
- `int refillRate`  
  _final_
- `int tokens`  
  _private_
- `long tokensToAdd`

#### Methods / Constructors

- **method** `void channelRead(ChannelHandlerContext ctx, Object msg)`  
  _public_
- **ctor** `fireChannelRead(msg)`
- **ctor** `forEnclosingClass()`
- **ctor** `if(tokensToAdd > 0L)`
- **ctor** `if(this.tokens > 0)`
- **ctor** `min(this.maxTokens, this.tokens + tokensToAdd)`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **method** `public RateLimitHandler(int maxTokens, int refillRate)`
- **method** `void refillTokens()`  
  _private_
- **ctor** `refillTokens()`

