## Functions:

## Types:
### DataPacket
cpp definition:
```
typedef struct DataPacket {
    // ip and port of the sender
    uint8_t sender_addr_data[28]; // has the capacity to contain both sockaddr_in (for ipv4) and sockaddr_in6 (for ipv6)
    
    int size;
    uint8_t* data;
} DataPacket;
```
example c# definition
```
[StructLayout(LayoutKind.Sequential)]
public struct DataPacket
{
    [MarshalAs(UnmanagedType.ByValArray, SizeConst = 28)]
    public byte[] sender_addr_data; // a byte array describing info about the sender. again just a sockaddr_in or sockaddr_in6

    public int size;        // This contains the packet data length
    public IntPtr data;     // Pointer to the actual packet data
}
```
for further information regarding sockaddr_in and sockaddr_in6 look at [this limux man page](https://man7.org/linux/man-pages/man3/sockaddr.3type.html#SYNOPSIS)