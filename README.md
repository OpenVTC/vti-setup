# VTI Setup

Setup guides for the **Verifiable Trust Infrastructure** stack — VTA, DID Host, and the DIDComm Mediator — and for the things people do on top of it.

> **Which branch?** This repository has two long-lived branches. [`main`](https://github.com/OpenVTC/vti-setup/tree/main) holds the guides for the last VTI release, verified on that release's builds; follow it unless you want to try what's coming. [`development`](https://github.com/OpenVTC/vti-setup/tree/development) holds the guides for the next release, verified on the services' current `main/` builds, which change as the projects merge work, so expect rough edges between runs. If you follow `development`, take the setup script in [Explore 01, Step 3](sysop/explore/01-server-setup.md#step-3-run-the-setup-script) from it too: replace `main` with `development` in the script's download URL. At each release, `development` is merged into `main`. The [Versions](#versions) section says which builds the branch you're reading was verified on. To contribute, open pull requests against `development`.

The repo is organized by **who you are**, not by which service you're touching. Pick your role and follow the path.

---

## Pick your role

### [Developer](developer/)

You use OpenVTC to participate in one or more VTCs. You'll run a Personal VTA for your keys, drive it from the OpenVTC CLI/TUI, and join communities to present and collect credentials.

→ [`developer/`](developer/) · stand up a Personal VTA, install the TUI, join your first community

### [Community Manager](community-manager/)

You operate a VTC: bootstrap the community, set join and role policies, manage the ACL, review what automation can't decide.

→ [`community-manager/`](community-manager/) · bootstrap a VTC, ship policies, run the community

### [Sysop](sysop/)

You run the VTI services so the other two can do their jobs. Provision the host, stand up VTA + Mediator + DID Hosting Daemon.

→ [`sysop/`](sysop/) · **explore** the VTI end-to-end on a throwaway VM, or **deploy** a hardened VTA Farm on Kubernetes

---

## Versions

The guides track coordinated VTI releases, not nightly builds. The last release is **VTI-Fig** ([release notes](https://github.com/OpenVTC/openvtc/releases/tag/VTI-Fig)). Ahead of the next release, the walkthrough and developer guides are verified on the `main` builds of 2026-12-11, which [Server Setup](sysop/explore/01-server-setup.md#main-builds-what-this-version-of-the-guides-was-verified-on) shows how to install. Each guide states the builds it was verified with in a **Verified with** table near the top; trust that table over anything else.

Nightly builds are still published, and [Server Setup](sysop/explore/01-server-setup.md#step-5-install-service-binaries) shows how to install them. They can be ahead of the guides, and they are only kept for a week or two, so a run on them can't be reproduced later. The guides are updated once per release, when every page is re-run on the release's builds.

Two parts are not on those builds:

- [Explore 03](sysop/explore/03-verifiable-git-infrastructure.md) was a one-off run on the **2026-10-22 nightly**. It needs a GitHub organization owner, so it isn't re-run with each release.
- The VTA Farm path of [developer 01](developer/01-personal-vta.md) needs an email sign-up, so the automated runs skip it. Its page says which parts are older.

Every run is automated: the terminal tools are driven through tmux on a fresh Ubuntu server, and the browser and passkey screens through headless Chromium with a virtual passkey. Nothing is tested on macOS, Windows/WSL, or with a hardware security key unless a page says so.

---

## Components

```mermaid
graph TB
    subgraph DEV["Developer"]
        OVTC["OpenVTC TUI\n(mint personas, join and take part in VTCs)"]
        PVTA["Personal VTA\n(the developer's master key store)"]
    end

    subgraph VTI["Verifiable Trust Infrastructure (VTI)"]
        subgraph COMM["Verifiable Trust Community (VTC)"]
            ADMIN["VTC Admin UI\n(community manager, browser)"]
            VTC["VTC Service\n(join policy, members, trust registry)"]
            CVTA["Community VTA\n(the community's master key store)"]
        end
        TR["Trust Registry\n(trust records; queried over TRQP / DIDComm / TSP)"]
        MED["DIDComm Mediator\n(shared message relay)"]
        DIDHost["DID Hosting Service\n(shared did:webvh hosting)"]
    end

    PNM["PNM CLI\n(VTA admin tooling)"]

    OVTC -->|"DIDComm / TSP"| PVTA
    ADMIN --> VTC
    VTC -->|"REST / DIDComm / TSP"| CVTA
    PNM -.->|"REST / DIDComm / TSP"| PVTA
    PNM -.->|"REST / DIDComm / TSP"| CVTA
    CVTA -->|"provisions context, DID + keys (sealed bundle)"| MED
    CVTA -->|"provisions context, DID + keys (sealed bundle)"| DIDHost
    CVTA -->|"provisions context, DID + keys (sealed bundle)"| TR
    VTC -->|"writes trust records (DIDComm / TSP)"| TR
    TR <-->|"DIDComm / TSP"| MED
    PVTA <-->|"DIDComm / TSP"| MED
    CVTA <-->|"DIDComm / TSP"| MED
    PVTA -->|"publishes DIDs via"| DIDHost
    VTC -->|"publishes VTC DID via"| DIDHost
    MED -->|"resolves DIDs via"| DIDHost
```

A developer runs a **Personal VTA** and drives it from **OpenVTC**. The community runs its own **Community VTA**, with the **VTC Service** on top of it and the **VTC Admin UI** as the community manager's way in. The two sides never talk directly: join requests, credentials, and approvals travel over the shared **Mediator**, and every DID involved is published through the shared **DID Host**. **PNM** administers either VTA. The **Trust Registry** keeps the trust records the community publishes; the VTC writes to it as its administrator, and it takes its own DID and keys from the Community VTA like every other service. All three transports — REST, DIDComm v2, and TSP (Trust Spanning Protocol) — are enabled on the VTA, Mediator, DID Host, and VTC in the guides here; each client uses whichever the service advertises in its DID document.

| Component | Repo | Role |
| --- | --- | --- |
| **VTA** | [OpenVTC/verifiable-trust-infrastructure](https://github.com/OpenVTC/verifiable-trust-infrastructure) | Master key store — manages BIP-39 seed, DIDs, contexts, and ACL |
| **DID Host** | [affinidi/affinidi-webvh-service](https://github.com/affinidi/affinidi-webvh-service) | Hosts `did:webvh` DID documents publicly |
| **Mediator** | [affinidi/affinidi-messaging-mediator](https://github.com/affinidi/affinidi-messaging-mediator) | DIDComm v2 relay and message routing |
| **VTC** | [OpenVTC/verifiable-trust-infrastructure](https://github.com/OpenVTC/verifiable-trust-infrastructure) | Community service — join policy, members, trust registry, and the VTC Admin UI for community managers |
| **Trust Registry** | [affinidi/affinidi-trust-registry-rs](https://github.com/affinidi/affinidi-trust-registry-rs) | Trust records for a community, queried over TRQP, DIDComm, and TSP; identity held in the Community VTA |
| **OpenVTC** | [OpenVTC/openvtc](https://github.com/OpenVTC/openvtc) | Developer TUI for driving a Personal VTA — mint personas, join and participate in VTCs |
| **VTA Farm** | [ic3software/vtafarm-k8s](https://github.com/ic3software/vtafarm-k8s) · [vtafarm-api](https://github.com/ic3software/vtafarm-api) · [vtafarm](https://github.com/ic3software/vtafarm) | Hardened multi-tenant Kubernetes platform that hosts VTAs, with master seeds held in HashiCorp Vault |

---

## Contributing

If you've followed a path and have notes, fixes, or a new tested combination to add, open a PR against the relevant persona folder. Stub pages (marked _Not yet written_) are tracked roadmap, not abandoned drafts — please fill one in if you've done the work.
