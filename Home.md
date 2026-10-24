# Perilune documentation

> Release status: alpha.2 changes are **unreleased until** the matching
> `v0.1.0-alpha.2` release is published. Use the alpha.1 guides for alpha.1 installs.

These guides describe **0.1.0-alpha.2**. Use the copy inside an install bundle or
the repository’s matching release tag when running an older version. `main` may
describe unreleased changes. Feature guides name their first public release. The [Wiki](https://github.com/colecrouter/perilune/wiki) is the primary reading location; these matching sources also ship in release bundles.

## Start here

- [Install and connect](Installation): Docker, owner setup, Moonraker, camera and slicer entry points.
- [Upgrade and rollback](Upgrading): explicit versions, consistent backups and fresh-volume restore.
- [Installation settings](Installation-settings): origins, secrets, live-workflow gates and camera deployment.
- [Deployment](Deployment): HTTPS proxy, service layout and off-host backups.

## Use Perilune

Start with [Overview and everyday printing](Overview).

| Area                                                        | Guide                                                                             |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Job library, uploads, OrcaSlicer and browser pairing        | [Jobs and slicers](Jobs-and-slicers)                                                       |
| Camera sources, quality and local USB                       | [Camera setup](Cameras), [compatibility](Camera-compatibility)         |
| Physical control opt-ins and recovery                       | [Live controls](Live-controls), [action receipts](Action-receipts)                  |
| Configuration drafts, editor assistance and reviewed saving | [Configuration](Configuration)                                                 |
| Bed mesh, Z and calibration workflows                       | [Bed mesh](Bed-mesh), [Calibration](Calibration), [PID](PID-calibration) |
| Console, macro history and shortcuts                        | [Console](Console)                                                             |
| Layout, display and device preferences                      | [Preferences](Preferences), [Notifications](Notifications)                  |
| SMTP, email verification and account recovery               | [Email and recovery](Accounts-and-email)                                            |

The in-app **Help** page links to everyday workflows. Screenshots use synthetic
fixtures; no private printer configuration or captured media is published.

## Preview

![Printer controls using synthetic simulator data](https://raw.githubusercontent.com/colecrouter/perilune/v0.1.0-alpha.2/docs/images/controls.png)

<details><summary>Phone layout</summary>

<img src="https://raw.githubusercontent.com/colecrouter/perilune/v0.1.0-alpha.2/docs/images/overview-mobile.png" width="390" alt="Perilune Overview on a phone using synthetic data" />

</details>

## Help and acceptance

- [Locks, failures and recovery](Recovery)
- [Accounts and browser pairing](Accounts)
- [Filament-change compatibility](Filament-changes)
- [Alpha acceptance and known limits](Alpha-acceptance)

## Build and maintain

- [Development/source installations](Development)
- [Contributing](https://github.com/colecrouter/perilune/blob/v0.1.0-alpha.2/CONTRIBUTING.md)
- [Release policy and maintainer procedure](https://github.com/colecrouter/perilune/blob/v0.1.0-alpha.2/docs/releases.md)
- [Architecture and implementation scope](https://github.com/colecrouter/perilune/blob/v0.1.0-alpha.2/docs/architecture.md)

The Wiki is published from an explicit release tag using the [maintainer procedure](https://github.com/colecrouter/perilune/blob/v0.1.0-alpha.2/docs/releases.md#wiki-publication).
