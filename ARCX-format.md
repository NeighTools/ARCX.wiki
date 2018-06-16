## Format structure (basic idea)

### Archive structure

```c
struct ARC 
{
    char[] magic = "ARCX"; //note that this is the direct ASCII byte representation, does not use the established string format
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
    int32 chunkID;            // Chunk ID that has the file
    uint16 contentType;         // Such as TEX texture, DDS texture
    uint64 offset;             // Offset within a chunk
    uint64 size;               // Size of the file. Used to determine the number of chunks to read (?)
}
```

#### Archive Chunks

```c
struct ArchiveChunk
{
    int32 ID;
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

