## Package name

`any.domain.com/any/path/SOFTWARE_NAME`

## nami.json

Put `nami.json` to your server: `https://any.domain.com/any/path/nami.json`

```
{
    "version": "v1.0.0",
    "files": [
        "https://any.any.domain.com/any/any/path/BINARY_FILE"
    ]
}
```

Binary file name format: `COMMAND_OS_ARCH`

| OS        | ARCH     |
| --------- | -------- |
| darwin    | 386      |
| darwin    | amd64    |
| freebsd   | 386      |
| freebsd   | amd64    |
| linux     | 386      |
| linux     | amd64    |
| linux     | arm64    |
| netbsd    | 386      |
| netbsd    | amd64    |
| openbsd   | 386      |
| openbsd   | amd64    |
| openbsd   | arm64    |
| windows   | 386      |
| windows   | amd64    |

> For Windows file, append .exe to file name

Example: `brook_linux_amd64`, `brook_windows_amd64.exe`

