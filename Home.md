**Whittle** is free, open-source parametric 3D CAD for everyone: first-timers, makers, designers and engineers.
Sketch a shape, pull it into 3D, round the edges, and export it for 3D printing, laser cutting, CNC or other CAD software.

It uses a real CAD kernel (OpenCascade), so you get exact solids, true fillets and STEP export, not just meshes.

## Install in one line

| System | Run this |
|---|---|
| **Windows** (PowerShell) | `irm https://raw.githubusercontent.com/anand34577/whittle/main/install.ps1 \| iex` |
| **macOS** and **Linux** (Terminal) | `curl -fsSL https://raw.githubusercontent.com/anand34577/whittle/main/install.sh \| sh` |
| **Server** on Linux, bare metal or LXC | `curl -fsSL https://raw.githubusercontent.com/anand34577/whittle/main/install.sh \| sh -s -- --server` |
| **Server** with Docker | `docker run -d --name whittle -p 8080:8080 -v whittle-data:/data --restart unless-stopped ghcr.io/anand34577/whittle:latest` |

Prefer clicking? Download an installer from the [latest release](https://github.com/anand34577/whittle/releases/latest). Details for every system: **[Installation](Installation)**.

## Which one do I need?

| | Desktop app | Self-hosted server | Static web build |
|---|---|---|---|
| Best for | one person, works offline | families, teams, classrooms, several computers | trying it out, embedding |
| Sign-in | none | your choice: none, accounts, single sign-on, or both | none |
| Your designs | ordinary `.whittle` files anywhere on your disk | each person's library on the server | browser storage and downloads |
| Version history | every save keeps the previous copy on your computer | every save is a version on the server | every save keeps a copy in the browser |
| Install | [Installation](Installation) | [Self-Hosting](Self-Hosting) or [Docker](Docker) | [Building from source](Building-from-source) |

## New here?

1. [Getting Started](Getting-Started): your first part in five minutes.
2. [The Interface](The-Interface): what's on the screen.
3. [Sketching](Sketching) and [3D Features](3D-Features): the tools.
4. [Keyboard Shortcuts](Keyboard-Shortcuts): work faster.

Stuck? See **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)**, or [open an issue](https://github.com/anand34577/whittle/issues).

## All pages

**Using Whittle**
- [Getting Started](Getting-Started)
- [The Interface](The-Interface)
- [Sketching](Sketching)
- [3D Features](3D-Features)
- [Parts Library and Templates](Parts-Library-and-Templates)
- [Parameters and Formulas](Parameters-and-Formulas)
- [Timeline and Selection](Timeline-and-Selection)
- [Measure, View and Appearance](Inspect-View-and-Appearance)
- [Files, Import and Export](Files-Import-and-Export)
- [Version History](Version-History)
- [Errors and Warnings](Errors-and-Warnings)
- [Keyboard Shortcuts](Keyboard-Shortcuts)

**Installing**
- [Installation](Installation): Windows, macOS, Linux
- [Updating and Uninstalling](Updating-and-Uninstalling)

**Running a server**
- [Self-Hosting](Self-Hosting): Linux, LXC, Proxmox
- [Docker](Docker)
- [Configuration](Configuration): every setting
- [Single Sign-On](Single-Sign-On): Authentik, Keycloak, Authelia, Google, Entra ID…
- [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy)
- [Users and Administration](Users-and-Administration)
- [Backups and Upgrades](Backups-and-Upgrades)

**Help and development**
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Building from source](Building-from-source)
