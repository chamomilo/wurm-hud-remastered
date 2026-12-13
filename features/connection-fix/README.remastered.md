# Connection Fix

Remastered implements the TCP close handling from Ago's ConnectionFix
v0.15-82d9bd8. The supplied `connectionfix.jar` has SHA-256
`860e893a18a03827bc77eae6e6fda75aea78b839d1e3b162d8e80ca08b638d31`.

When the native nonblocking socket read returns end-of-stream,
`SocketConnection.tick()` throws the `IOException` handled by Wurm's normal
disconnect path. Zero-byte reads and incoming data follow the usual path.

The module is enabled by default. Its switch takes effect after a complete
client restart. If present, rename the standalone `mods/connectionfix.properties`
descriptor to `connectionfix.properties.disabled` before starting Remastered.
