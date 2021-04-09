## All you have to do: just upload binary files into Github Releases

File name format: `COMMAND_OS_ARCH`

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

**❤️That's all. END❤️**

## User can install via nami

```
$ nami install github.com/yourusername/reponame
```

## Or upload binary files to Github Releases via Nami

Config github.token

```
$ nami config github.token <TOKEN>
```

Put all binary files into a directory

```
$ nami release github.com/yourusername/reponame any_version_string /path/to/binaries/directory/
```

> [Want to use your own server?](Own-Server)