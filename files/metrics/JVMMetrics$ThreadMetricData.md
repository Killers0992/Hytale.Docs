# metrics/JVMMetrics$ThreadMetricData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/JVMMetrics$ThreadMetricData.java`

## Types

### class `ThreadMetricData`

```java
class ThreadMetricData
```

#### Fields

- `MetricsRegistry<ThreadMetricData> METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<StackTraceElement> STACK_TRACE_ELEMENT_METRICS_REGISTRY`  
  _final_
- `Thread thread`  
  _final_
- `MetricsRegistry<ThreadGroup> threadGroup`
- `ThreadInfo threadInfo`  
  _final_
- `ThreadMXBean threadMXBean`  
  _final_

#### Methods / Constructors

- **ctor** `register("Parent", ThreadGroup::getParent, threadGroup)`
- **method** `public ThreadMetricData(ThreadInfo threadInfo, Thread thread, ThreadMXBean threadMXBean)`

