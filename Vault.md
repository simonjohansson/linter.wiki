# Errors

## BAD_VALUE

If you have specified a secret like ((name.firstname)) you **must** stick it in Vault.

i.e
```
# Cannot resolve 'firstname' in '/concourse/org/appName/name'

$ vault write concourse/org/appName/name firstname=Simon
```