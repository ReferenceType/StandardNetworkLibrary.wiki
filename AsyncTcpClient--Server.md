# Async Tcp Client / Server
- It is wrapped around SocketAsyncEventArgs to Send/Receive bytes without data manupulation.
- Async Tcp client/server is core tcp model where byte data is send very efficiently.
- it is optimised for high traffic small messages where under load messages are concataned and sent as batch.
- it is capable of large transfers like file. But it is reccomended to chink the file instead of sending it as singleton.
- it is using memory pooling, which reduces GC pressure significantly.
- It is also optimised for high amount of connect disconnect scenarios.
## Initialisation
 To initialise server and you can simply:
```c
 AsyncTcpServer server = new AsyncTcpServer(port:20008);
 server.OnClientAccepted += HandleAccept;
 server.OnClientDisconnected += HandleDisconnect;
 server.OnBytesReceived += ServerBytesReceived;
 server.StartServer();
```
```c
  AsyncTpcClient client = new AsyncTpcClient();
  client.OnDisconnected += HandleDC;
  client.OnBytesReceived += ClientBytesReceived;
  client.Connect("127.0.0.1", 20008);
```
To send data with client:
```c
 byte[] data = new byte[10000];
 client.SendAsync(data);
 client.SendAsync(data, offset:200, count:50);
```
To send data with server:
```c
 Guid ClientId;
 server.SendAsync(ClientId, data);
 server.SendAsync(ClientId, data, offset:200, count:50);
```
Where client id comes from on accepted callback.
## Send Behaviour
Sends never block the caller(until you reached max buffered memory limit). If send operation detects the underlying socket is busy with previous send, it will queue/buffer the messages. Once the send operation is complete socket will check the state of message buffer. if buffer is not empty it will loop another send. Note that this operation sends entire buffer in bulk, not a single message. This provides great efficiency on small high traffic messages.
## Receive behaviour
Receive is an async callback from socket. To keep message consistency Receive wont be looped until your OnBytesReceived callback returns.
<br/>Remember that the buffer you receive on your callback is sockets buffer region.
<br/>If you want to store this bytes, you must do a copy or it will be overwritten on next receive.

# Configuration
I reccommend not changing the default configuration in terms of socket and send receive buffer sizes, unless you have a spesific reason.

if you want to limit your max memory you can change:
```c
server.MaxIndexedMemoryPerClient;
client.MaxIndexedMemory;
```
which will block the traffic once the threashold is reached, until bufferred bytes are cleared.
## **Important**
There is an important configuration you should take into account Which you must set before starting the server:
```c
client.GatherConfig = ScatterGatherConfig.UseQueue;
server.GatherConfig = ScatterGatherConfig.UseBuffer;
```
Determines whether to use queue or buffer for message gathering mechanism.
<br/><br/> UseQueue requires your byte[] sources to be not modified after send.
Queue copies the data during the send operation from the array reference. 
<br/>Hence, your data may be copied asyncronusly.
<br/><br/> UseBuffer will copy your data into a buffer on caller thread immediately. During socket send, a buffer swap will be performed(WriteBuffer and SenbdBuffer).
<br/> This means you can modify or reuse your data safely.

Queue implementation is more efficient and maybe suitable static resources or for short lived disposable data i.e.(Encoding.UTF8.GetBytes(string)).
<br/> Buffer provides data safety where your send byte[] or segment can be reused for manupulation, i.e. Streams.
# Full example
All examples cam be found on Examples.
```c

AsyncTcpServer server = new AsyncTcpServer(20008);
server.OnBytesReceived += ServerBytesReceived;
server.StartServer();

AsyncTpcClient client = new AsyncTpcClient();
client.OnBytesReceived += ClientBytesReceived;
client.Connect("127.0.0.1", 20008);
client.SendAsync(Encoding.UTF8.GetBytes("Hello I'm a client!"));

void ServerBytesReceived(Guid clientId, byte[] bytes, int offset, int count)
{
    Console.WriteLine(Encoding.UTF8.GetString(bytes, offset, count));
    server.SendBytesToClient(clientId, Encoding.UTF8.GetBytes("Hello I'm the server"));
}

void ClientBytesReceived(byte[] bytes, int offset, int count)
{
    Console.WriteLine(Encoding.UTF8.GetString(bytes, offset, count));
}
```


