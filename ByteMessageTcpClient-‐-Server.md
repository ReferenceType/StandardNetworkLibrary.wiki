# ByteMessageTcpClient/Server
It is build open AsyncTcpClient/Server, where only difference is messages are sent with 4 byte lenght header.

For detailed info, please refer [AsyncTcpClient/Server](https://github.com/ReferenceType/StandardNetworkLibrary/wiki/AsyncTcpClient-%E2%80%90-Server)
- Byte fragmentation occurs when message size exceeds max MTU. Which is around 1500 bytes and can be lower than that. 
- Each receiver unit on server and client side has statefull message extractor where full messages are extracted from fragmented bytes by using lenght info.
- Messages are guaranted to reach destionation atomically without fragmentation.

# Example
```c
ByteMessageTcpServer server = new ByteMessageTcpServer(20008);
server.OnBytesReceived += ServerBytesReceived;
server.StartServer();

ByteMessageTcpClient client = new ByteMessageTcpClient();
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