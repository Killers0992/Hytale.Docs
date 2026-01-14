# common/util/HardwareUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/common/util/HardwareUtil.java`

## Types

### class `HardwareUtil`

```java
public class HardwareUtil
```

#### Fields

- `String content`
- `String content`
- `Supplier<UUID> LINUX`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `Supplier<UUID> MAC`  
  _final_
- `UUID machineId`
- `return machineId`
- `return machineId`
- `Matcher matcher`
- `Matcher matcher`
- `Matcher matcher`
- `Matcher matcher`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `String output`
- `String output`
- `String output`
- `Path path`
- `Process process`
- `int PROCESS_TIMEOUT_SECONDS`  
  _final_
- `UUID uuid`
- `return uuid`
- `UUID uuid`
- `return uuid`
- `UUID uuid`
- `return uuid`
- `Pattern UUID_PATTERN`  
  _final_
- `Supplier<UUID> WINDOWS`  
  _final_

#### Methods / Constructors

- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception exception)`
- **ctor** `catch(Exception e)`
- **ctor** `catch(Exception e)`
- **ctor** `destroyForcibly()`
- **ctor** `forEnclosingClass()`
- **ctor** `fromString(content)`
- **method** `UUID getUUID()`  
  _static_
- **ctor** `if(output != null)`
- **ctor** `if(output != null)`
- **ctor** `if(uuid != null)`
- **ctor** `if(output != null)`
- **ctor** `if(uuid != null)`
- **ctor** `if(output != null)`
- **ctor** `if(output != null)`
- **ctor** `if(machineId != null)`
- **ctor** `if(machineId != null)`
- **ctor** `if(output != null)`
- **ctor** `if(uuid != null)`
- **ctor** `log("Failed to get Hardware UUID")`
- **ctor** `matcher(line)`
- **ctor** `matcher(line)`
- **ctor** `matcher(line)`
- **ctor** `matcher(output)`
- **method** `new MatchException(null, null)`
- **ctor** `of("/sys/class/dmi/id/product_uuid", new String[0])`
- **ctor** `parseUuidFromOutput(output)`
- **ctor** `parseUuidFromOutput(output)`
- **ctor** `parseUuidFromOutput(output)`
- **method** `UUID parseUuidFromOutput(String output)`  
  _static_
- **method** `UUID readMachineIdFile(Path path)`  
  _static_
- **ctor** `runCommand(new String[] { "reg", "query", "HKLM\\SOFTWARE\\Microsoft\\Cryptography", "/v", "MachineGuid" })`
- **ctor** `runCommand(new String[] { "wmic", "csproduct", "get", "UUID" })`
- **ctor** `runCommand(new String[] { "/usr/sbin/ioreg", "-rd1", "-c", "IOPlatformExpertDevice" })`
- **ctor** `runCommand(new String[] { "/usr/sbin/system_profiler", "SPHardwareDataType" })`
- **ctor** `runCommand(new String[] { "dmidecode", "-s", "system-uuid" })`
- **method** `String runCommand(String... command)`  
  _static_
- **method** `new RuntimeException("Failed to get hardware UUID for Windows - registry, PowerShell, and wmic all failed")`
- **method** `new RuntimeException("Failed to get hardware UUID for macOS - ioreg and system_profiler both failed")`
- **method** `new RuntimeException("Failed to get hardware UUID for Linux - all methods failed")`
- **method** `new RuntimeException("Unknown OS!")`
- **ctor** `start()`
- **ctor** `switch(SystemUtil.TYPE)`
- **ctor** `trim()`
- **ctor** `trim()`
- **ctor** `trim()`

