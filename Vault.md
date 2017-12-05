# Errors

## LINTER_ERROR: 
If you have secrets in `vars` you **must** start your linter with token to Vault so the linter can resolve the secrets and verify that the secrets you have specified are actually present.

i.e
```
docker run -v $PWD:/opt/code linter -t lint -v vaultToken
```

You get the token by....
```
fill in.
```

## BAD_VALUE: key error

Keys **must** be defined like `((map.value))`

## BAD_VALUE: cannot resolve

If you have specified a secret like ((name.firstname)) you **must** stick it in Vault.

i.e
```
# Cannot resolve 'firstname' in '/concourse/org/appName/name'

$ vault write concourse/org/appName/name firstname=Simon
Success! Data written to: concourse/engineering-enablement/test-repo/name
```

## BAD_VALUE: upper case
keys in the `vars` map **must** be all upper case.

i.e 
```
vAr <- BAD
VAR <- GOOD
```