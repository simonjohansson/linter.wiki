# Errors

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