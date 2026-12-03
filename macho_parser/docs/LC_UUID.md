# LC_UUID

`LC_UUID` stores a 128-bit build UUID for a Mach-O image.
## Layout

```c
struct uuid_command {
    uint32_t cmd;       /* LC_UUID (0x1b) */
    uint32_t cmdsize;   /* 24 bytes */
    uint8_t  uuid[16];  /* Raw UUID bytes */
};
```

The UUID begins 8 bytes into the load command. Tools display the 16 bytes as 32 hexadecimal digits.

## Matching a dSYM

A crash report records the build UUID of each loaded image. To symbolicate an address, find the dSYM slice whose UUID matches the image’s UUID. An executable and its embedded dynamic frameworks each have their own UUIDs, so compare the dSYM for the image named in the crash report. [Apple’s guide to locating a missing dSYM](https://developer.apple.com/documentation/xcode/locating-a-missing-debug-symbol-file)

```sh
./macho_parser --command LC_UUID sample.out
xcrun otool -l sample.out | grep -A 2 LC_UUID
```

## How the linker generates it

By default, Apple’s linker derives the build UUID from a hash of the linked output. A reproducible relink can therefore produce the same UUID. The linker’s `-random_uuid` option generates a random UUID, and `-no_uuid` omits the load command. [Apple TN3178](https://developer.apple.com/documentation/technotes/tn3178-checking-for-and-resolving-build-uuid-problems)

In Apple’s published `ld64-957.1` source, `OutputFile::computeContentUUID` uses SHA-256. It hashes the output buffer, excluding certain regions when present, such as embedded bitcode and STABS debug records. The output filename and an optional build context name can also contribute to the hash. The linker sets the UUID version and variant bits in the digest and copies the first 16 bytes into `LC_UUID`. When ad hoc signing is enabled, it computes the code-signing page hashes after writing the UUID. [UUID calculation](https://github.com/apple-oss-distributions/ld64/blob/f60a74eaa2c99585de1dc0f2820e7a9f8aaf522c/src/ld/OutputFile.cpp#L3844-L3977) · [Linker call site](https://github.com/apple-oss-distributions/ld64/blob/f60a74eaa2c99585de1dc0f2820e7a9f8aaf522c/src/ld/OutputFile.cpp#L4119-L4133)

Xcode 15 introduced `ld_prime` as the default linker. The SHA-256 details above apply to the published classic `ld64` implementation.
