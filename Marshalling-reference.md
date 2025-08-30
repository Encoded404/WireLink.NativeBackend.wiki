
this shows how to ensure types are being handled with minimal marshalling

## blittable types (cpp type in brackets)
blittable means they wont incur any significant marshalling. you can simply pass these as basic arguments

all the whole number are also supported in their opposite variants (unsigned/signed)

* byte   (uint8_t)
* short  (int16_t)
* int    (int32_t)
* long   (int64_t)
* float/single (float)
* double       (double)

## byte[]
### C# to cpp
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
### cpp to C#
the most optimal way is to create the buffer on the c# side, transfer it as a int pointer, fill it on the cpp side. and get the data on the c# side
```
[DllImport("native.dll")]
static extern bool FillBuffer(IntPtr buffer, int bufferSize, out int actualSize);

void CallFill()
{
    byte[] buffer = new byte[expectedSize];
    GCHandle handle = GCHandle.Alloc(buffer, GCHandleType.Pinned);
    try
    {
        IntPtr ptr = handle.AddrOfPinnedObject();
        // buffer is filled in cpp with no copying
        FillBuffer(ptr, buffer.Length, out int size);
    }
    finally
    {
        handle.Free();
    }
}
```
if this is unsuited for the task you can create it on the cpp side and copy it to a buffer in c#
```
[DllImport("native.dll")]
static extern bool GetBuffer(out IntPtr dataPtr, out int size);

byte[] CallGet()
{
    IntPtr ptr;
    GetBuffer(out ptr, out int size);
    byte[] managed = new byte[size];
    Marshal.Copy(ptr, managed, 0, size);
    Marshal.FreeCoTaskMem(ptr); // or custom free
    return managed;
}
```
this is slighly less effecient due to needing to copy the array
## bool
### C# to cpp
bools are stored as 1 bytes in both cpp and c#, but because PInvoke is normally used with win32 which expects a BOOL (cpp bool defined by windows, 4 bytes) it needs to be explicitly specified to be 1 byte
```
[DllImport("native.dll")]
static extern void PassBool([MarshalAs(UnmanagedType.U1)] bool value);
```
### cpp to C#
```
[DllImport("native.dll")]
[return: MarshalAs(UnmanagedType.U1)]
static extern bool GetFlagExplicit();
```
## structs
structs can be transferred with blitting by only using blittable types and writing ``[StructLayout(LayoutKind.Sequential)]`` before the struct