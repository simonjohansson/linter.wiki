# Errors

## MISSING_FILE
If you have a test task you **must** have a `test.sh` file in the root of your repo that specifies how you want to test your project.

For example, the content of `test.sh` might look like

```bash
#!/usr/bin/env bash
./gradlew test
```

## NOT_EXECUTABLE
Your `test.sh` file must be executable

`chmod +x test.sh`