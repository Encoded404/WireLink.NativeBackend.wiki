
***
this defines how to ensure types are being handled with minimal marshalling

* byte[]:
needs to be pinned in c# before being passed as a pointer
```
[DllImport("native.dll")]
private static extern void ProcessData(IntPtr data, int length);

void CallNative(byte[] buffer)
{
    GCHandle handle = GCHandle.Alloc(buffer, GCHandleType.Pinned);
    try
    {
        IntPtr ptr = handle.AddrOfPinnedObject();
        ProcessData(ptr, buffer.Length);
    }
    finally
    {
        handle.Free();
    }
}
```

[* Bool:](Bool)
bools are stored as 1 bytes in both cpp and c#, but because PInvoke is normally used with win32 which expects a BOOL (cpp bool defined by windows, 4 bytes) it needs to be explicitly specified to be 1 byte
```
[MarshalAs(UnmanagedType.U1)]
bool value

[DllImport("native.dll")]
static extern void PassBool([MarshalAs(UnmanagedType.U1)] bool value);
```