# Serialized Network
Set of classes that define client server models for sending and receiving serialised messages instead of raw bytes.
- Advantage of using this classes instead of serialising and deserialising manually is performance benefit.
- Serialisation and deserialisation avoids extra copy.
- All features of [AsyncTcpClient/Server](https://github.com/ReferenceType/StandardNetworkLibrary/wiki/AsyncTcpClient-%E2%80%90-Server) and [SSLClient/Server](https://github.com/ReferenceType/StandardNetworkLibrary/wiki/SSLClient-%E2%80%90-Server) applies. Because at core level they are reused

## How it works
All serialised network types share same base generic class.
```csharp
 public class PureProtoServer : GenericServer<ProtoSerializer>
 {
     public PureProtoServer(int port, bool writeLenghtPrefix = true) : base(port, writeLenghtPrefix)
     {
     }
 }

 public class PureProtoClient : GenericClient<ProtoSerializer>
 {
 }
```
Generic models serialises according to provided serialiser.

Implementation classes exist on their assemblies. They are kept as seperate assemblis to avoid dependencies when you dont need to use them.

Theese classes consist of:
- JsonServer/Client
- NetSerialiserServer/Client
- MessagePackServer/Client
- PureProtoServer/Client

The API is identical for all types.

## Secure Variants
Secure variants have the same API as the regular ones, except for the certificates. Which follows the same analogy of SSL Client/Server for Initialisation and CertificateValidationCallback.
```csharp
public class PureSecureProtoServer : GenericSecureServer<ProtoSerializer>
{
    public PureSecureProtoServer(int port, X509Certificate2 certificate, bool writeLenghtPrefix = true)
           : base(port, certificate, writeLenghtPrefix) {}
}

public class PureSecureProtoClient : GenericSecureClient<ProtoSerializer>
 {
     public PureSecureProtoClient(X509Certificate2 certificate, bool writeLenghtPrefix = true) 
            : base(certificate, writeLenghtPrefix) {}
 }

```
Theese classes consist of:
- SecureJsonServer/Client
- SecureNetSerialiserServer/Client
- SecureMessagePackServer/Client
- PureSecureProtoServer/Client

# Example
To keep it simple and avoid repetition Only the protobuf example is provided.
The API is identical for all types.
```csharp
 [ProtoContract]
 class SampleMessage : IProtoMessage
 {
     [ProtoMember(1)]
     public string sample;
 }
 private static void ExamplePureProto()
 {
     PureProtoServer server = new PureProtoServer(11234);
     server.StartServer();

     server.BytesReceived += (clientId,bytes, offset, count) => 
     {
         SampleMessage msg = server.Serializer.Deserialize<SampleMessage>(bytes, offset, count);
         Console.WriteLine(msg.sample);
         msg.sample = "Jesse Lets cook";
         server.SendAsync(clientId,msg);
     };

     PureProtoClient client = new PureProtoClient();
     client.Connect("127.0.0.1", 11234);

     client.BytesReceived += (bytes, offset, count) =>
     {
         SampleMessage msg = client.Serializer.Deserialize<SampleMessage>(bytes, offset, count);
         Console.WriteLine(msg.sample);
     };

     client.SendAsync(new SampleMessage() { sample = "Yo! Mr White" });
     Console.ReadLine();
 }
```