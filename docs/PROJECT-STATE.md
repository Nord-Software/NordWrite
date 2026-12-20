# Nord Write: current builds and storage

Nord Write is the shared writing app. It is developed here and integrated into
TypewriterOS; the standalone app and the appliance image are separate releases.

| Build | Current state |
| --- | --- |
| Debian 13 AMD64 | Published 0.4.1 development preview, with native visual manuscript editing. See the [release](https://github.com/serjykalstryke/NordWrite/releases/tag/write-3b41d6b76994). |
| Native NordOS | Current development source integrates persistent User API document sessions. It can reopen authorized documents and save edits through the session. See the [VM lifecycle test](https://github.com/serjykalstryke/NordOS/blob/main/implementations/nordos-independent/tests/write-lifecycle.md). |
| TypewriterOS | Bundled in the separately released [0.4.2 writing appliance](https://github.com/serjykalstryke/TypewriterOS/releases/tag/v0.4.2); its pinned build is not automatically updated by this repository. |
| Windows and macOS | Toolkit previews exist for these platforms, but Nord Write application releases are not established by those SDKs. |

Local writing does not require an online account. The optional Nord Cloud
reference server is privately deployable; it is not a public managed service.
See the [server guide](../cloud/README.md) for the supported sync workflow
and its limits.
