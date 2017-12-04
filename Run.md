# Schema

command: str, required


# Errors
## MISSING_FIELD: command
`command` **must** a relative path from repo root to a executable script for the task
for exampel `test.sh`, `ci/test.sh`, `my-path-relative-to-root/some-path/doSomething.sh`

For example, the content of the file at path `command` might look like

```bash
#!/usr/bin/env bash
./gradlew clean test
```

## MISSING_FIELD: image
`image` **must** be docker image to run the `command` in. 

If you just want to do something simple like running a static binary, or show the content of the filesystem I reccomend `busybox`.

## MISSING_FILE
The specified file in the `command` field must exist on the filesystem

## NOT_EXECUTABLE
The specified file in the `command` field must be executable

`chmod +x path-to-file-specified-in-command`