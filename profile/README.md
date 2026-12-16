# Hi, I'm Maximilian Locke

[![GitHub followers](https://img.shields.io/github/followers/derlocke-ng?style=flat-square&logo=github&label=followers)](https://github.com/derlocke-ng?tab=followers)
[![Website](https://img.shields.io/badge/website-derlocke.com-0a7ea4?style=flat-square)](https://derlocke.com)
[![Kiwi Network](https://img.shields.io/badge/Kiwi%20Network-kiwi--network.eu-84cc16?style=flat-square)](https://kiwi-network.eu)
[![PayPal](https://img.shields.io/badge/PayPal-support%20the%20work-0070ba?style=flat-square&logo=paypal&logoColor=white)](https://paypal.me/derlockeNG)

I'm an IT freelancer and open-source builder based in Germany. I build Linux software, privacy-oriented
networking tools, self-hosted infrastructure, automation, and web applications. The main body of my work is the
[Kiwi Network](https://github.com/derlocke-ng/kiwi-network), an ecosystem of interoperable tools for private
networks, desktops, and self-hosted services.

## What I work on

- **Linux systems:** Fedora, Debian, Bluefin, GNOME, systemd, Podman, and desktop integration.
- **Private networking:** WireGuard, VPN and proxy management, Tor, browser profiles, and fail-closed networking.
- **Self-hosting:** modular services, encrypted private nodes, Android control, and containerized workloads.
- **Automation and web apps:** CLI tools, graphical installers, static sites, Nostr-based apps, and developer utilities.

## Featured projects

| Project | What it does | Live GitHub counters |
| --- | --- | --- |
| [kiwi-network](https://github.com/derlocke-ng/kiwi-network) | Website, documentation, and starting point for the Kiwi Network ecosystem. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-network?style=flat-square&logo=github&label=stars) |
| [kiwi-server](https://github.com/derlocke-ng/kiwi-server) | Builds a private network of self-hosted services on your own machines, with updates, backups, encryption, and a control page. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-server?style=flat-square&logo=github&label=stars) ![downloads](https://img.shields.io/github/downloads/derlocke-ng/kiwi-server/total?style=flat-square&logo=github&label=downloads) |
| [kiwi-proxy](https://github.com/derlocke-ng/kiwi-proxy) | Creates and manages proxy tunnels for Kiwi clients and containerized applications. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-proxy?style=flat-square&logo=github&label=stars) |
| [kiwi-fox](https://github.com/derlocke-ng/kiwi-fox) | Runs portable Firefox, LibreWolf, Camoufox, and Tor Browser profiles through Kiwi proxy routes. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-fox?style=flat-square&logo=github&label=stars) |
| [kiwi-updater](https://github.com/derlocke-ng/kiwi-updater) | A command-line and graphical app store for installing and maintaining Kiwi desktop applications. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-updater?style=flat-square&logo=github&label=stars) |
| [kiwi-app](https://github.com/derlocke-ng/kiwi-app) | Android control frontend for monitoring machines, services, containers, access, and emergencies. | ![stars](https://img.shields.io/github/stars/derlocke-ng/kiwi-app?style=flat-square&logo=github&label=stars) ![downloads](https://img.shields.io/github/downloads/derlocke-ng/kiwi-app/total?style=flat-square&logo=github&label=downloads) |

## Kiwi Network ecosystem

<details>
<summary><strong>Server, services, and modules</strong></summary>

- [kiwi-stack](https://github.com/derlocke-ng/kiwi-stack) runs service bundles with rootless Podman or Docker Compose.
- [kiwi-custodia](https://github.com/derlocke-ng/kiwi-custodia) runs applications behind Kiwi proxy tunnels.
- [kiwi-hotspot](https://github.com/derlocke-ng/kiwi-hotspot) serves proxy profiles over a Wi-Fi hotspot.
- [kiwi-agent](https://github.com/derlocke-ng/kiwi-agent) provides desktop enrollment and agent functionality.
- [kiwi-modules](https://github.com/derlocke-ng/kiwi-modules),
  [kiwi-modules-community](https://github.com/derlocke-ng/kiwi-modules-community), and
  [kiwi-modules-personal](https://github.com/derlocke-ng/kiwi-modules-personal) hold core, community, and personal
  service modules.
- [kiwi-mail](https://github.com/derlocke-ng/kiwi-mail) is the developing privacy-mail service.
- [kiwi-os](https://github.com/derlocke-ng/kiwi-os) is an early-stage operating-system repository.

</details>

<details>
<summary><strong>Privacy and networking</strong></summary>

- [kiwi-killswitch](https://github.com/derlocke-ng/kiwi-killswitch) is a fail-closed VPN firewall for GNOME.
- Proxy providers are implemented by
  [kiwi-plugin-vpn](https://github.com/derlocke-ng/kiwi-plugin-vpn),
  [kiwi-plugin-tor](https://github.com/derlocke-ng/kiwi-plugin-tor),
  [kiwi-plugin-myst](https://github.com/derlocke-ng/kiwi-plugin-myst), and
  [kiwi-plugin-9proxy](https://github.com/derlocke-ng/kiwi-plugin-9proxy).
- [kiwi-providers](https://github.com/derlocke-ng/kiwi-providers) is an early-stage provider integration repository.

</details>

<details>
<summary><strong>Desktop, updates, and deployment</strong></summary>

- [ensconce](https://github.com/derlocke-ng/ensconce) automates modular post-install setup for Bluefin-DX.
- [kiwi-cli-tools-desktop](https://github.com/derlocke-ng/kiwi-cli-tools-desktop) contains focused desktop utilities.
- [kiwi-catalog](https://github.com/derlocke-ng/kiwi-catalog),
  [kiwi-catalog-dev](https://github.com/derlocke-ng/kiwi-catalog-dev), and
  [kiwi-template](https://github.com/derlocke-ng/kiwi-template) provide application catalogs and app scaffolding.
- [kiwi-desktop](https://github.com/derlocke-ng/kiwi-desktop) is an early-stage desktop repository.

</details>

<details>
<summary><strong>Web framework, apps, and identity</strong></summary>

- [kiwi-framework](https://github.com/derlocke-ng/kiwi-framework) is a distributed, federated Nostr-based web app
  framework, with [armory](https://github.com/derlocke-ng/armory) as its app hub.
- [kiwi-web-catalog](https://github.com/derlocke-ng/kiwi-web-catalog) indexes web frameworks, hubs, and apps.
- [kiwi-icons](https://github.com/derlocke-ng/kiwi-icons) contains the Kiwi ecosystem icon set.
- [kiwi-network-welcome](https://github.com/derlocke-ng/kiwi-network-welcome) is the introductory Kiwi Network
  repository.

</details>

## Other projects

Selected independent tools and experiments:

| Project | Focus |
| --- | --- |
| [kiwi-gen](https://github.com/derlocke-ng/kiwi-gen) | Browser-based SSH keys, SSH certificates, TLS certificates, and an encrypted local vault. |
| [gnome-monitor](https://github.com/derlocke-ng/gnome-monitor) | GNOME display-profile management backed by Mutter's D-Bus API. |
| [syncman](https://github.com/derlocke-ng/syncman) | GUI and systemd-service management for local file and save-game synchronization. |
| [queens-maiden-save-mod](https://github.com/derlocke-ng/queens-maiden-save-mod) | Safe quicksave and quickload support for *Queen's Domain*. |
| [mullvad-socks5](https://github.com/derlocke-ng/mullvad-socks5) | Generated Mullvad SOCKS5 proxy lists for FoxyProxy and private DNS tooling. |
| [smartfritz](https://github.com/derlocke-ng/smartfritz) | A personal grow-light scheduler designed to run as a service or Kiwi module. |
| [derlocke-blog](https://github.com/derlocke-ng/derlocke-blog) | Lightweight static blog with an authenticated browser editor, RSS, search, and scheduled publishing. |
| [emuOS](https://github.com/derlocke-ng/emuOS) | NixOS-based emulation appliance with ES-DE, encrypted storage, and synchronized saves. |

Additional web, hosting, visual, and experimental work:
[freelancing](https://github.com/derlocke-ng/freelancing),
[dlhost-eu](https://github.com/derlocke-ng/dlhost-eu),
[webdemos](https://github.com/derlocke-ng/webdemos),
[wallpapers](https://github.com/derlocke-ng/wallpapers),
[asterix-remastered](https://github.com/derlocke-ng/asterix-remastered),
[kiwi-game](https://github.com/derlocke-ng/kiwi-game), and the early-stage Phoenix
([desktop](https://github.com/derlocke-ng/phoenix-desktop),
[server](https://github.com/derlocke-ng/phoenix-server), and
[documentation](https://github.com/derlocke-ng/phoenix-docs)) experiments.

Public forks used for related work: [fullscreen-avoider-ng](https://github.com/derlocke-ng/fullscreen-avoider-ng) and
[strfry](https://github.com/derlocke-ng/strfry).

<details>
<summary><strong>Archived projects</strong></summary>

Historical and learning projects remain available as
[EnigmaJS](https://github.com/derlocke-ng/EnigmaJS),
[awesome-linux](https://github.com/derlocke-ng/awesome-linux),
[devboard](https://github.com/derlocke-ng/devboard),
[pongjs](https://github.com/derlocke-ng/pongjs), and
[weaponized-js](https://github.com/derlocke-ng/weaponized-js).

</details>

## Technology

Representative technologies across these repositories include **Python, JavaScript, Shell, Kotlin, HTML/CSS,
Linux, GNOME, systemd, Podman, Docker Compose, WireGuard, Tor, Nostr, and NixOS**.

## Support the work

If a project is useful to you, optional support helps fund continued development and maintenance:

[![Support via PayPal](https://img.shields.io/badge/PayPal-support%20with%20PayPal.me-0070ba?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/derlockeNG)

## Contact

- Website: [derlocke.com](https://derlocke.com)
- Kiwi Network: [kiwi-network.eu](https://kiwi-network.eu)
- GitHub: [@derlocke-ng](https://github.com/derlocke-ng)
- E-mail: [info@derlocke.com](mailto:info@derlocke.com)
