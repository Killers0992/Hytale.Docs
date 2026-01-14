# builtin/landiscovery/LANDiscoveryThread.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/landiscovery/LANDiscoveryThread.java`

## Types

### class `LANDiscoveryThread`

```java
class LANDiscoveryThread extends Thread
```

#### Fields

- `InetAddress address`
- `ByteBuf buf`
- `int LAN_DISCOVERY_PORT`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `int maxPlayers`
- `String name`
- `DatagramPacket packet`
- `InetSocketAddress publicAddress`
- `byte[] receiveBuf`
- `byte[] REPLY_HEADER`  
  _final_
- `byte[] REQUEST_HEADER`  
  _final_
- `byte[] sendData`
- `DatagramPacket sendPacket`
- `byte[] serverName`
- `MulticastSocket socket`  
  _private_

#### Methods / Constructors

- **ctor** `buffer()`
- **ctor** `catch(SocketException e)`
- **ctor** `catch(Throwable t)`
- **ctor** `close()`
- **method** `new DatagramPacket(receiveBuf, receiveBuf.length)`
- **ctor** `getAddress()`
- **ctor** `getBytes(StandardCharsets.US_ASCII)`
- **ctor** `getBytes(StandardCharsets.US_ASCII)`
- **ctor** `getBytes(StandardCharsets.UTF_8)`
- **ctor** `getBytesRelease(buf)`
- **ctor** `getLogger()`
- **ctor** `getMaxPlayers()`
- **ctor** `getNonLoopbackAddress()`
- **ctor** `getServerName()`
- **method** `MulticastSocket getSocket()`  
  _public_
- **ctor** `if(address instanceof java.net.Inet4Address)`
- **method** `else if(address instanceof java.net.Inet6Address)`
- **ctor** `if(this.socket != null)`
- **method** `public LANDiscoveryThread()`
- **ctor** `log("Bound to UDP 0.0.0.0:5510 for LAN discovery")`
- **ctor** `log("No public address to send as response!")`
- **ctor** `log("Exception in lan discovery listener:")`
- **ctor** `log("Exception in lan discovery listener:")`
- **ctor** `log("Stopped listing on UDP 0.0.0.0:5510 for LAN discovery")`
- **method** `new MulticastSocket(5510)`
- **ctor** `receive(packet)`
- **method** `void run()`  
  _public_
- **ctor** `send(sendPacket)`
- **ctor** `setBroadcast(true)`
- **ctor** `setDaemon(true)`
- **ctor** `super("LAN Discovery Listener")`
- **ctor** `writeByte(0)`
- **ctor** `writeByte(4)`
- **ctor** `writeByte(16)`
- **ctor** `writeBytes(REPLY_HEADER)`
- **ctor** `writeBytes(serverName)`
- **ctor** `writeShortLE(serverName.length)`

