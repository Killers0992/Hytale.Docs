# server/core/util/thread/TickingThread.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/thread/TickingThread.java`

## Types

### class `TickingThread`

```java
abstract class TickingThread implements Runnable /* */
```

#### Fields

- `long beforeTick`
- `HistoricMetric bufferedTickLengthMetricSet`  
  _private_
- `boolean daemon`  
  _final_
- `long delta`
- `return false`
- `return false`
- `int i`
- `int NANOS_IN_ONE_MILLI`  
  _final_
- `int NANOS_IN_ONE_SECOND`  
  _final_
- `AtomicBoolean needsShutdown`  
  _final_
- `StringBuilder sb`
- `long SLEEP_OFFSET`  
  _static_
- `long sleepLength`
- `CompletableFuture<Void> startedFuture`  
  _private_
- `Thread thread`  
  _private_
- `Thread thread`
- `String threadName`  
  _final_
- `long tickLength`
- `int tickStepNanos`  
  _private_
- `int tps`  
  _private_
- `int TPS`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `append('\n')`
- **method** `new AssertionError("Assert not in ticking thread!")`
- **method** `new AtomicBoolean(true)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `catch(Throwable t)`
- **ctor** `catch(InterruptedException ignored)`
- **ctor** `clear()`
- **method** `void clearMetrics()`  
  _public_
- **ctor** `complete(null)`
- **ctor** `debugAssertInTickingThread()`
- **method** `void debugAssertInTickingThread()`  
  _public_
- **ctor** `equals(this.thread)`
- **method** `HistoricMetric getBufferedTickLengthMetricSet()`  
  _public_
- **method** `Thread getThread()`  
  _protected_
- **method** `int getTickStepNanos()`  
  _public_
- **method** `int getTps()`  
  _public_
- **ctor** `if(sleepLength > 0L)`
- **ctor** `if(this.thread == null)`
- **ctor** `if(i > 30000)`
- **ctor** `interrupt()`
- **method** `boolean interrupt()`  
  _public_
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **ctor** `interrupt()`
- **method** `boolean isIdle()`  
  _protected_
- **method** `boolean isInThread()`  
  _public_
- **method** `boolean isStarted()`  
  _public_
- **ctor** `log("Exception in thread %s:", this.thread)`
- **ctor** `nanoTime()`
- **ctor** `onShutdown()`
- **method** `void onShutdown()`  
  _abstract_
- **ctor** `onShutdown()`
- **ctor** `onSpinWait()`
- **ctor** `onStart()`
- **method** `void onStart()`  
  _protected_
- **method** `void run()`  
  _public_
- **ctor** `setDaemon(this.daemon)`
- **method** `void setThread(Thread thread)`  
  _protected_
- **method** `void setTps(int tps)`  
  _public_
- **ctor** `sleep(sleepLength / 1000000L)`
- **method** `CompletableFuture<Void> start()`  
  _public_
- **ctor** `start()`
- **method** `void stop()`  
  _public_
- **ctor** `stop()`
- **method** `new StringBuilder()`
- **ctor** `this(threadName, 30, false)`
- **method** `new Thread(this, this.threadName)`
- **method** `void tick(float paramFloat)`  
  _abstract_
- **method** `public TickingThread(String threadName)`
- **method** `public TickingThread(String threadName, int tps, boolean daemon)`

