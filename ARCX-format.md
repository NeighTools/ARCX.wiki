## Format structure (basic idea)

### Primitive types

```c
struct string 
{
    uint16 charDataLength; //This is length in bytes, not characters. 
    //Easier to go readBytes(length) and decode that using the .NET UTF-16 converter
    wchar[] characters;
}
```

### Archive structure

```c
struct ARC 
{
    string magic = "ARCX";
    uint16 version;
    uint64 headerOffset;
    blob compressedChunks;
    Header header;
}
```

#### Header

```c
struct Header
{
    uint64 fileCount;
    File[fileCount] files;
    uint32 targetChunkSize;
    uint64 chunkCount;
    ArchiveChunk[chunkCount] chunks;
}
```

#### Entries

```c
struct File
{
    string path;               // Path of the file. Can contain subdirectories separated by "/"
    uint8 contentType;         // Such as audio, texture
    uint8 contentSubtype;      // Such as TEX, raw DX5
    uint64 size;               // Size of the file. Used to determine the number of chunks to read (?)
    uint32 chunkID;            // Chunk ID that has the file
    uint64 offset;             // Offset within a chunk
}
```

#### Archive Chunks

```c
struct ArchiveChunk
{
    uint8 compressionType;
    uint8 compressionFlags;
    uint32 CRC32;
    uint64 offset;
    uint64 compressedLength;
    uint64 uncompressedLength;
}
```

```c
enum compressionType
{
    uncompressed = 0,
    lz4 = 1,
    zstd = 2,
    brotli = 3,
    lzham = 4,
    lzma = 5
}
```

