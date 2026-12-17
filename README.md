# releases

This repository lists the offchain services that [Kayron] deploys to each
environment. The versions themselves come from the service repositories, so you
do not have to change anything in here in order to deploy.

## Deploying

Do this in the repository of the service, e.g. `splits-lite` or
`infrastructure`.

| Environment  | How to deploy             |
| ------------ | ------------------------- |
| `testing`    | push to `testing`         |
| `staging`    | merge into `main`         |
| `production` | create a Github release   |

- If a service has no `testing` branch, then `testing` runs `main`. Delete the
  branch in the service repository once you are done testing, otherwise `testing`
  stays on it.
- Drafts and pre-releases are not deployed. Release tags must look like `v1.2.3`.
- Nothing is deployed until the Docker image exists. If a deployment does not
  start, check the `Docker Push` workflow of the service. That workflow also
  fails if you push a commit to `testing` that was built before. You can ignore
  that, because the image already exists.

### Rolling back production

1. Edit an older Github release of the service and select "Set as the latest
   release". Only the 30 most recent release images are kept.
2. If the bad deployment is still in progress, cancel the update of the
   `server-prod` stack in CloudFormation. Nothing else is deployed until it
   stops.

Creating a new release deploys again. For `kayron` itself, pin the version as
described below instead. Never go below `v0.6.0`, because older versions do not
understand `auto`.

### Pinning a version

Replace `auto: true` with e.g. `release: "v0.5.0"` in this repository. Changes
made in here are deployed as follows.

- `testing` uses the `testing` branch. Do not delete it, because `mcp` is only
  defined there.
- `staging` uses the `main` branch
- `production` uses the latest Github release of this repository

## Environments

The following environments exist today based on their respective naming
conventions. We can add and remove permanent test environment if need be.

- `development` aka `dev`: this is your machine, localhost etc, we run docker compose here
- `testing` aka `test`: this is the cloud, AWS etc, first line of defense via integration tests etc
- `staging` aka `stage`: this is the cloud, AWS etc, second line of defense via smoke tests etc
- `production` aka `prod`: this is the cloud, AWS etc, we live and die by the sword here

## Schema

Releases must be defined in the [./infrastructure/](./infrastructure/) and
[./service/](./service/) folders, which may contain nested folder structures
themselves. If you want to change the way release definitions are loaded, then
have a look at [this pull request](https://github.com/0xSplits/kayron/pull/45),
where the release loader whitelist got introduced.

Our proprietary release schema is define by our deployment operator Kayron in
[./pkg/release/schema](https://github.com/0xSplits/kayron/tree/main/pkg/release/schema).
If you want to modify the way releases are defined, then you have to make sure
Kayron can find and interpret the desired schema changes.

```yaml
# service/service.yaml

- docker: "kayron"
  github: "kayron"
  deploy:
    auto: true

- docker: "specta"
  github: "specta"
  deploy:
    release: "v0.1.16"
```

[Kayron]: https://github.com/0xSplits/kayron
