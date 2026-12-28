<div align="center">

<img src="https://raw.githubusercontent.com/ferrisbuild-benchmarks/.github/main/profile/logo-3d.png" alt="FerrisBuild Benchmarks" width="92" />

# FerrisBuild Benchmarks

**Reproducible Bazel + FerrisBuild CI benchmarks on real-world open-source repositories.**

[![FerrisBuild](https://img.shields.io/badge/FerrisBuild-MIT-ea580c?style=flat-square)](https://github.com/ferrisbuild/ferrisbuild)
[![Cloud UI](https://img.shields.io/badge/BES_UI-app.ferris.build-0f172a?style=flat-square)](https://app.ferris.build)
[![Website](https://img.shields.io/badge/web-ferris.build-475569?style=flat-square)](https://ferris.build)

</div>

---

> **Note:** Every repository in this organization is an **unofficial proof of concept** built strictly to measure reproducible Bazel builds, remote caching, and remote execution (RBE) with [FerrisBuild](https://github.com/ferrisbuild/ferrisbuild). All credit, trademarks, and original licenses belong to their respective upstream projects. These are **not** competing forks.

## Benchmark Methodology

Every benchmark repository follows the same transparent rules:

1. **Clean upstream base:** forked directly from a pinned commit of the public upstream repository with zero proprietary code added.
2. **Public CI runs:** GitHub Actions workflows run publicly on a dedicated `bazel-benchmark` branch connected via OIDC to [FerrisBuild](https://app.ferris.build).
3. **Honest numbers:** we publish both **cold builds** and **typical warm incremental PR builds** (1-file edit), alongside the upstream GitHub Actions wall-clock baseline and direct BES links.

## Bazelized Benchmark Repositories

| Benchmark Fork | Upstream | Stack | Target Bazel Setup |
| :--- | :--- | :--- | :--- |
| [mattermost](https://github.com/ferrisbuild-benchmarks/mattermost) | `mattermost/mattermost` | Go + React/TypeScript + OCI | `rules_go` + `rules_vite` + `rules_oci` |
| [mattermost-desktop](https://github.com/ferrisbuild-benchmarks/mattermost-desktop) | `mattermost/desktop` | Electron + TypeScript + Native Addons | Bazel JS/TS + native C/C++ |
| [mattermost-mobile](https://github.com/ferrisbuild-benchmarks/mattermost-mobile) | `mattermost/mattermost-mobile` | React Native (iOS / Android) | `rules_react_native` + `rules_gradle` |
| [mattermost-plugin-calls](https://github.com/ferrisbuild-benchmarks/mattermost-plugin-calls) | `mattermost/mattermost-plugin-calls` | Go + TypeScript (WebRTC) | `rules_go` + `rules_vite` |
| [mattermost-plugin-boards](https://github.com/ferrisbuild-benchmarks/mattermost-plugin-boards) | `mattermost/mattermost-plugin-boards` | Go + TypeScript | `rules_go` + JS/TS |
| [onlyoffice-mattermost](https://github.com/ferrisbuild-benchmarks/onlyoffice-mattermost) | `ONLYOFFICE/onlyoffice-mattermost` | Go + TypeScript | `rules_go` + JS/TS |
| [mail2most](https://github.com/ferrisbuild-benchmarks/mail2most) | `Virtomize/mail2most` | Go | `rules_go` + `rules_oci` |
| [criu](https://github.com/ferrisbuild-benchmarks/criu) | `checkpoint-restore/criu` | C (Linux checkpoint/restore) | `rules_cc` (hermetic C + protobuf-c) |

## Upcoming Benchmarks

| Upstream Repository | Stack | Focus |
| :--- | :--- | :--- |
| `foxglove/foxglove-sdk` | Rust + C/C++ + Python (PyO3) + ROS 2 + WASM | `rules_rust` + `rules_cc` + `rules_py` (PyO3) |
| `truora/minidyn` | Go + Docker / testcontainers | `rules_go` + remote cache |

---

Want to benchmark your own repository (on `app.ferris.build` in 5 minutes via OIDC, or inside your own AWS/GCP VPC)? Visit [ferris.build](https://ferris.build) or open an issue in [ferrisbuild/ferrisbuild](https://github.com/ferrisbuild/ferrisbuild).
