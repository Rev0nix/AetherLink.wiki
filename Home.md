Welcome to the AetherLink wiki!
# Welcome to the AetherLink Wiki!

**AetherLink** is an open-source, cross-platform device continuity and ecosystem synchronization suite designed to seamlessly bridge **Android** smartphones and **Linux, Windows, and macOS** desktops. Powered by a modular **Rust** workspace core, a **Tauri + React (TypeScript)** desktop client, and a native **Kotlin + Jetpack Compose** Android application, AetherLink provides zero-cloud local network device discovery, QR-code pairing, bidirectional clipboard sync, remote file management, notification mirroring, screen streaming, and an integrated AI assistant.

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Monorepo Directory Structure](#monorepo-directory-structure)
3. [Core Features & Platform Matrix](#core-features--platform-matrix)
4. [Network & Pairing Protocol Lifecycle](#network--pairing-protocol-lifecycle)
5. [Rust Workspace Crates Breakdown](#rust-workspace-crates-breakdown)
6. [Desktop Application Architecture (Tauri + React)](#desktop-application-architecture-tauri--react)
7. [Android Application Architecture (Kotlin + Compose)](#android-application-architecture-kotlin--compose)
8. [Prerequisites & Build Guide](#prerequisites--build-guide)
9. [Quick-Launch & Deployment Scripts](#quick-launch--deployment-scripts)
10. [CI/CD Pipelines & Release Automation](#cicd-pipelines--release-automation)
11. [Current Project Status & Roadmap](#current-project-status--roadmap)

---

## System Architecture

AetherLink eliminates third-party cloud relays by keeping device communication local over Wi-Fi (via mDNS/NSD and direct TCP sockets) or over USB/Wireless debugging via an integrated Android Debug Bridge (ADB) module.

```text
+-------------------------------------------------------------------------------+
|                             AetherLink Ecosystem                              |
+---------------------------------------+---------------------------------------+
|       Desktop Client (Tauri v2)       |     Android Client (Kotlin/Compose)   |
|  - Frontend: React 18 + TS + Vite     |  - UI: Jetpack Compose + Material 3   |
|  - State & Routing: Store + Router    |  - Architecture: Clean Arch + MVVM    |
|  - Backend: Rust (src-tauri)          |  - Services: Foreground + NSD + Tile  |
|  - Network: Embedded TCP & mDNS       |  - Network: TCP Client & ConnectionMgr|
+-------------------+-------------------+-------------------+-------------------+
                    |                                       |
                    +----------> Local Area Network <-------+
                          (1. mDNS / NSD Service Discovery
                           2. Direct TCP Socket Transport
                           3. QR Code Cryptographic Handshake
                           4. ADB USB/Wi-Fi Fallback Bridge)
                                        |
                    +-------------------+-------------------+
                    |        Shared Rust Workspace          |
                    |  core | protocol | device | common    |
                    |  ai | crypto | database | network     |
                    |  plugin | streaming | sync            |
                    +---------------------------------------+

AetherLink/
├── .github/workflows/
│   ├── ci.yml                     # Automated build, lint, and test CI pipeline
│   └── release.yml                # Multi-platform release artifact builder
├── apps/
│   ├── android/                   # Native Android application (Kotlin + Jetpack Compose)
│   │   ├── app/src/main/
│   │   │   ├── AndroidManifest.xml
│   │   │   └── java/com/aetherlink/android/
│   │   │       ├── core/          # Design system (Color, Theme, Type), components, QR scanner
│   │   │       ├── domain/        # Clean Architecture models, repositories, use cases
│   │   │       ├── feature/       # Screens (Home, Devices, Pairing, Clipboard, Files, Mirroring, Notifications, AI, Settings)
│   │   │       ├── protocol/      # Wire message definitions (DeviceInfo, Message, MessageType, PairPayloads)
│   │   │       ├── service/       # Background services, NSD discovery, TCP ConnectionManager, Quick Tile, Floating Bubble
│   │   │       ├── ui/            # Navigation graph, BottomBar, StatusCard
│   │   │       └── viewmodel/     # HomeViewModel state management
│   │   └── gradle/                # Gradle wrapper & libs.versions.toml
│   └── desktop/                   # Cross-platform Desktop application (Tauri + React + TypeScript)
│       ├── src/
│       │   ├── components/        # Sidebar, TopBar, DeviceCard, PairingModal, DeviceActions, File UI components
│       │   ├── layouts/           # MainLayout wrapper
│       │   ├── pages/             # Dashboard, Devices, DeviceDetails, FileExplorer, Clipboard, Notifications, Settings
│       │   ├── router/            # Client-side route definitions
│       │   ├── services/          # Tauri IPC invocation bridge (tauri.ts)
│       │   ├── store/             # Global application state (appStore.ts)
│       │   └── types/             # TypeScript interfaces (device.ts, file.ts)
│       └── src-tauri/             # Rust Tauri host backend
│           ├── capabilities/      # Tauri v2 security permissions (default.json)
│           └── src/
│               ├── commands/      # Tauri IPC handlers (device.rs, features.rs, pairing.rs)
│               └── network/       # Local discovery (discovery.rs) & TCP server (tcp_server.rs)
├── crates/                        # 11 modular Rust workspace libraries
│   ├── ai/                        # AI assistant abstractions
│   ├── common/                    # Shared types (device, connection, battery, constants, error)
│   ├── core/                      # App lifecycle, config, device_manager, event bus, plugin registry
│   ├── crypto/                    # Encryption & key exchange primitives
│   ├── database/                  # Local persistence & state storage
│   ├── device/                    # Device management, ADB bridge, pairing, file service
│   ├── network/                   # Low-level transport abstractions
│   ├── plugin/                    # Extensible plugin trait system
│   ├── protocol/                  # Cross-platform wire protocol & serialization
│   ├── streaming/                 # Low-latency screen mirroring & media streaming
│   └── sync/                      # Clipboard & state synchronization engine
├── Cargo.toml                     # Root Rust workspace manifest
├── aetherlink.desktop             # Linux XDG desktop entry launcher
├── deploy-release.sh              # Automated release packaging & deployment script
├── launch-desktop.sh              # Linux / macOS quick-start script
├── launch-desktop.ps1             # Windows PowerShell quick-start script
└── launch-desktop.bat             # Windows Command Prompt quick-start script
