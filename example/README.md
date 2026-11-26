# Example

Given the following version in `pubspec.yaml`:

```yaml
version: 1.2.0+44
```

Read the version name:

```console
$ dart run pubspec_version_tool get only-version-name
1.2.0
```

Read the build number:

```console
$ dart run pubspec_version_tool get --only-build-number
44
```

Update the version:

```bash
dart run pubspec_version_tool set 1.2.0+45
```
