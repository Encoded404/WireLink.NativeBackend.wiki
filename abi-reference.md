## Functions:

## Types:
### EndPoint
cpp definition:
```
#pragma pack(push, 1)
typedef struct EndPoint {
    uint8_t ip[16]; // IPv6 or IPv4 address
    uint16_t port;
} EndPoint;
```
c# example definition:
```
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct Endpoint
{
    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 16)]
    public byte[] ip; // a byte array describing either the Ipv6 or Ipv4 address of the remote endpoint 
    public ushort port;
}
```
### DataPacket
cpp definition:
```
#pragma pack(push, 1)
typedef struct DataPacket {
    // ip and port of the sender/receiver
    EndPoint RemoteEndpoint;
    
    uint32_t size;
    uint8_t* data;
} DataPacket;
```
example c# definition
```
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct DataPacket
{
    public Endpoint RemoteEndpoint; // a byte array describing info about the sender. again just a sockaddr_in or sockaddr_in6

    public uint size;        // This contains the packet data length
    public IntPtr data;     // Pointer to the actual packet data
}
```