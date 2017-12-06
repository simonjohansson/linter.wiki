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

To add a deploy key for your repo

* Generate a new keypair
```
$ ssh-keygen -f /tmp/deployKey
```

* Stick the content of the public key, `/tmp/deployKey.pub` in `https://github.com/springernature/YOUR-REPO/settings/keys/new`

* Stick the content of the private and public key in vault.

```
$ vault write /concourse/YOUR-ORG/YOUR-REPO-NAME/deploy-key \
  private="$(cat /tmp/deployKey)" \
  public="$(cat /tmp/deployKey.pub)"
```