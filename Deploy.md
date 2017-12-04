# Schema
```
---
env: str, required=True
manifest: str, required=False, default = 'manifest.yml'
vars: map<str, str>
```

# Errors

## MISSING_FIELD: env
Top level key `env` **must** be set to the Cloud Foundry environment you wish to deploy to, i.e `live`/`dev` which corresponds to a Cloud Foundry space.

## MISSING_FILE
You **must** have a valid Cloud Foundry manifest the path specified by the `manifest` field

## BAD_VALUE: vars
keys in the `vars` map **must** be all upper case.

i.e 
```
vAr <- BAD
VAR <- GOOD
```

## BAD_VALUE: secret value
If you have specified a secret value in `vars` it **must** be present in `/concourse/TEAM_NAME/PIPELINE_NAME/foo_param` in our Vault!

## LINTER_ERROR: 
If you have secrets in `vars` you **must** start your linter with token to Vault so the linter can resolve the secrets and verify that the secrets you have specified are actually present.

i.e
```
docker run -v $PWD:/opt/code linter -t lint -v vaultToken
```