# What is this?
[Concourse](https://concourse.ci) is awesome!

But, the configuration of a pipeline can be a bit... verbose.

Sometimes you just want to test, build and deploy to Cloud Foundry without understand all of the millions of configuration options presented by Concourse.

Oh, and it integrates seamlessly with [HashiCorp Vault](https://www.vaultproject.io) and Github for auth to Vault and Concourse.

# What this does.
This simply takes a root of a repo, looks for a `.ci.yml` file, and if present lints the shit out the repo.

## Lint

Using this tool you can lint your repository to make sure it conforms to the opinions of the project.

```
$ tree -a
.
├── .ci.yml
└── build.sh

$ cat .ci.yml
org: engineering-enablement
repo:
  uri: https://github.com/simonjohansson/linter.git

tasks:
- task: run
  command: relative/path/from/root/test.sh
  image: openjdk:8-slim
  vars:
    MY_ENV_VAR: yolo
    CLIENT_SECRET: ((oauth-secrets.client_secret))
- task: run
  command: build.sh
  image: openjdk:8-slim
- task: deploy

$ lint
Required Files
	No errors!

Required Fields
	No errors!

Repo
	No errors!

Run
	NOT_EXECUTABLE		File 'build.sh' is not executable
	How to fix:		https://github.com/simonjohansson/linter/wiki/Run#not_executable

Run
	MISSING_FILE		File 'relative/path/from/root/test.sh' is not found
	How to fix:		https://github.com/simonjohansson/linter/wiki/Run#missing_file

	BAD_VALUE		Cannot resolve 'client_secret' in '/springernature/engineering-enablement/linter/oauth-secrets' or '/springernature/engineering-enablement/oauth-secrets'
	How to fix:		https://github.com/simonjohansson/linter/wiki/Vault#bad_value-cannot-resolve

Deploy
	MISSING_FIELD		Required fields 'api, organization, password, space, username' are missing
	How to fix:		https://github.com/simonjohansson/linter/wiki/Deploy#missing_field

	MISSING_FILE		Cannot find Cloud Foundry manifest at path 'manifest.yml'
	How to fix:		https://github.com/simonjohansson/linter/wiki/Deploy#missing_file


Please fix the issues :_(
```

As you can see, there is some helpful links to documentation on how to fix the problems you are having.

## Build

If the linter passes, you can build a Concourse pipeline.

```
$ tree -a
.
├── .ci.yml
├── build.sh
├── manifest.yml
└── relative
    └── path
        └── from
            └── root
                └── test.sh

$ cat .ci.yml
org: engineering-enablement
repo:
  uri: https://github.com/simonjohansson/linter.git

tasks:
- task: run
  command: relative/path/from/root/test.sh
  image: openjdk:8-slim
  vars:
    MY_ENV_VAR: yolo
    CLIENT_SECRET: ((oauth-secrets.client_secret))
- task: run
  command: build.sh
  image: openjdk:8-slim
- task: deploy
  organization: myorg
  space: space-to-deploy-to
  api: https://api.cf....
  username: ((cf-credentials.username))
  password: ((cf-credentials.password))

$ lint
Required Files
	No errors!

Required Fields
	No errors!

Repo
	No errors!

Run
	No errors!

Run
	No errors!

Deploy
	No errors!

No errors detected, yay!

$ build
---
resources:
- name: linter
  type: git
  source:
    uri: https://github.com/simonjohansson/linter.git
- name: deploy-myorg-space-to-deploy-to
  type: cf
  source:
    api: https://api.cf....
    username: ((cf-credentials.username))
    password: ((cf-credentials.password))
    organization: myorg
    space: space-to-deploy-to
    skip_cert_check: false
jobs:
- name: relative/path/from/root/test.sh
  serial: true
  plan:
  - get: linter
    trigger: true
  - task: relative/path/from/root/test.sh
    config:
      platform: linux
      image_resource:
        type: docker-image
        source:
          repository: openjdk
          tag: 8-slim
      params:
        MY_ENV_VAR: yolo
        CLIENT_SECRET: ((oauth-secrets.client_secret))
      run:
        path: ./relative/path/from/root/test.sh
        dir: linter
      inputs:
      - name: linter
- name: build.sh
  serial: true
  plan:
  - get: linter
    trigger: true
    passed:
    - relative/path/from/root/test.sh
  - task: build.sh
    config:
      platform: linux
      image_resource:
        type: docker-image
        source:
          repository: openjdk
          tag: 8-slim
      run:
        path: ./build.sh
        dir: linter
      inputs:
      - name: linter
- name: deploy-myorg-space-to-deploy-to
  serial: true
  plan:
  - get: linter
    trigger: true
    passed:
    - build.sh
  - put: deploy-myorg-space-to-deploy-to
    params:
      path: linter
      manifest: linter/manifest.yml
```

And there you have it, a Concourse pipeline.