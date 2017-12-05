# Errors
## BAD_VALUE 
`repo.uri` **must** be a valid Git uri, i.e `git@github.com:simonjohansson/linter.git` or `https://github.com/simonjohansson/linter.git`

## MISSING_FIELD
If `repo.uri` is a SSH connection you **must** specify a private key in `repo.private_key`. Please use a [Vault key](https://github.com/simonjohansson/linter/wiki/Vault)

i.e
```
repo:
  uri: git@github.com:simonjohansson/linter.git
  private_key: ((deploy-key.private))
```