# Errors

## MISSING_FIELD: org
Top level key `org` **must** be set to the Cloud Foundry org you wish to deploy to

## MISSING_FIELD: tasks
Top level key `tasks` **must** be a list of at least one of the following `run`, `deploy`

i.e

```
...
tasks:
 - task: run
 - task: run
 - task: deploy
```

## MISSING_FIELD: repo
Top level key `tasks` **must** exist

```
repo:
  uri: gituri.com/blah.git|git@github..../blah.git, required
  private_key: ((vault.var)), required if uri is SSH
```