## Just put your binary files into github releases

See [binary_file_name_format](https://github.com/txthinking/nami/wiki/Binary-file-name-format)

## Or release using nami

Config github.token

```
$ nami config github.token <TOKEN>
```

Put all binary files into a directory

```
$ nami release github.com/username/repo any_version_string /path/to/binaries/directory/
```