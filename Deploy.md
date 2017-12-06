# Errors

## MISSING_FILE
You **must** have a valid Cloud Foundry manifest the path specified by the `manifest` field

## BAD_VALUE: password
You **must** have password as a secret

i.e
```
-tasks:
- task: deploy
  password: ((cf-credentials.password))
```

## MISSING_FIELD
You must specify `api`, `organization`, `password`, `username`, `space`.

i.e
```
-tasks:
- task: deploy
  api: asdf
  organization: asdf
  password: asdf
  username: asdf
  space: asdf
```

## BAD_VALUE: password
You **must** have password as a secret

i.e
```
-tasks:
- task: deploy
  password: ((cf-credentials.password))
```
