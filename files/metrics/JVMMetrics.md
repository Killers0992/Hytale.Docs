# metrics/JVMMetrics.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/metrics/JVMMetrics.java`

## Types

### class `JVMMetrics`

```java
public class JVMMetrics
```

#### Fields

- `MetricsRegistry<ClassLoader> CLASS_LOADER_METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<ClassLoadingMXBean> classLoading`
- `MetricsRegistry<MemoryPoolMXBean> collectionUsageThreshold`
- `ThreadMetricData[] data`
- `return data`
- `MetricsRegistry<GarbageCollectorMXBean> GARBAGE_COLLECTOR_METRICS_REGISTRY`  
  _final_
- `int i`
- `MetricsRegistry<MemoryPoolMXBean> MEMORY_POOL_METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<MemoryUsage> MEMORY_USAGE_METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<MemoryMXBean> memoryBean`
- `MetricsRegistry<Void> METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<ThreadMetricData> METRICS_REGISTRY`  
  _final_
- `MetricsRegistry<OperatingSystemMXBean> operatingSystem`
- `MetricsRegistry<RuntimeMXBean> runtimeBean`
- `SecurityManager securityManager`
- `MetricsRegistry<StackTraceElement> STACK_TRACE_ELEMENT_METRICS_REGISTRY`  
  _final_
- `StackTraceElement[]> stackTraces`
- `Thread thread`  
  _final_
- `MetricsRegistry<ThreadGroup> threadGroup`
- `Long2ObjectOpenHashMap<Thread> threadIdMap`
- `ThreadInfo threadInfo`
- `ThreadInfo threadInfo`  
  _final_
- `ThreadInfo[] threadInfos`
- `ThreadMXBean threadMXBean`
- `ThreadMXBean threadMXBean`  
  _final_
- `MetricsRegistry<MemoryPoolMXBean> usageThreshold`

#### Methods / Constructors

- **ctor** `catch(UnsupportedOperationException unsupportedOperationException)`
- **ctor** `dumpAllThreads(true, true)`
- **ctor** `for(int i = 0; i < threadInfos.length; i++)`
- **ctor** `getAllStackTraces()`
- **ctor** `getBootClassPath()`
- **ctor** `getName()`
- **method** `new Long2ObjectOpenHashMap()`
- **ctor** `register("Parent", ClassLoader::getParent, CLASS_LOADER_METRICS_REGISTRY)`
- **ctor** `register("PeakUsage", MemoryPoolMXBean::getPeakUsage, MEMORY_USAGE_METRICS_REGISTRY)`
- **ctor** `register("Usage", MemoryPoolMXBean::getUsage, MEMORY_USAGE_METRICS_REGISTRY)`
- **ctor** `register("CollectionUsage", MemoryPoolMXBean::getCollectionUsage, MEMORY_USAGE_METRICS_REGISTRY)`
- **ctor** `register("Threads", aVoid -> { ThreadMXBean threadMXBean = ManagementFactory.getThreadMXBean()`
- **ctor** `register("SecurityManager", aVoid -> { SecurityManager securityManager = System.getSecurityManager()`
- **ctor** `register("Parent", ThreadGroup::getParent, threadGroup)`
- **method** `public ThreadMetricData(ThreadInfo threadInfo, Thread thread, ThreadMXBean threadMXBean)`

### class `ThreadMetricData`

```java
static class ThreadMetricData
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

