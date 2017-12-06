# Getting a token
Access your Personal Access Tokens in GitHub at https://github.com/settings/tokens. Generate a new token that has the scope read:org. Save the generated token. This is what you will provide to vault.

To login
```
$ vault auth -method=github token=TOKEN_FROM_ABOVE
```

The token will be stored at `~/.vault-token`
# Errors

## LINTER_ERROR: 
If you have secrets in `vars` you **must** start your linter with token to Vault so the linter can resolve the secrets and verify that the secrets you have specified are actually present.

i.e
```
docker run -v $PWD:/opt/code linter -t lint -v $(cat ~/.vault-token)
```

## BAD_VALUE: key error

Keys **must** be defined like `((map.value))`

## BAD_VALUE: cannot resolve

If you have specified a secret like ((name.firstname)) you **must** stick it in Vault.

There are two levels
```
/springernature/org/repoName/name have precedence over
/springernature/org/name
```


i.e
```
# Cannot resolve 'firstname' in '/springernature/engineering-enablement/test-repo/name' or '/springernature/engineering-enablement/name'

$ vault write /springernature/engineering-enablement/test-repo/name firstname=Simon
Success! Data written to: springernature/engineering-enablement/test-repo/name
```

## BAD_VALUE: upper case
keys in the `vars` map **must** be all upper case.

i.e 
```
vAr <- BAD
VAR <- GOOD
```