# Build

## Errors

### MISSING_FILE
If you have a build task you **must** have a `build.sh` file in the root of your repo that specifies how you want to build your project.

For example, the content of `build.sh` might look like

```bash
#!/usr/bin/env bash
./gradlew clean build -xtest
```

### NOT_EXECUTABLE
Your `build.sh` file must be executable

`chmod +x build.sh`