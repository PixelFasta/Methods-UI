# Methods


**Methods** is a cross-platform mod management interface for *Gorilla Tag*, designed and maintained by **[Speedy/Pixel](https://github.com)**. It provides a unified environment for deploying, configuring, and maintaining modifications across both **PCVR** and **Standalone (Meta Quest)** installations.

---

## Overview

Manual mod management often leads to version conflicts, missing dependencies, and corrupted game directories. Methods abstracts file-system operations behind a structured user interface, allowing users to manage plugins, dependencies, and configuration profiles reliably from a single application.

---

## Key Capabilities

* **Unified Multi-Platform Architecture:** Supports both PCVR (Steam and Oculus PC runtimes) and Standalone Meta Quest headsets via ADB.
* **Automated Dependency Resolution:** Identifies, retrieves, and configures required frameworks (such as BepInEx and Utilla) prior to mod deployment.
* **Non-Destructive State Management:** Enables users to toggle individual modifications or revert to a clean game directory without manual file deletion.
* **Profile Isolation:** Organizes mod configurations into distinct profiles to prevent cross-mod conflicts and simplify troubleshooting.
* **Streamlined Deployment:** Eliminates manual archive extraction and directory traversal through direct repository integration.

---

## Installation

1. Navigate to the [Releases](https://github.com/Methods-UI/releases) page and download the latest stable build.
2. Extract the archive contents to a dedicated local directory.
3. Launch `Methods.exe` and select your target runtime environment (**PCVR** or **Standalone**).
4. Verify your installation path when prompted, select the desired packages, and execute deployment.


