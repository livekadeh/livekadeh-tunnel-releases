<div align="center">

# 🚀 Livekadeh Tunnel — WireGuard Client & Encrypted VPN (لایوکده تانل)

**Fast Dual-Engine WireGuard Client & ChaCha20 Stream-Encrypted VPN Tunnel**  
*Android • Windows • macOS • iOS • Linux • MikroTik CHR (RouterOS v7)*

[![Latest Release](https://img.shields.io/github/v/release/livekadeh/livekadeh-tunnel-releases?color=00E5FF&label=Latest%20Release&logo=github&style=for-the-badge)](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/latest)
[![WireGuard Client](https://img.shields.io/badge/WireGuard_Client-Native_GoBackend_%26_Wintun-88171A?style=for-the-badge&logo=wireguard&logoColor=white)](https://www.wireguard.com/)
[![Docker Hub](https://img.shields.io/badge/Docker_Hub-livekadeh%2Flivekadeh--tunnel-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/livekadeh/livekadeh-tunnel)
[![Downloads](https://img.shields.io/github/downloads/livekadeh/livekadeh-tunnel-releases/total?color=00E676&label=Downloads&style=for-the-badge)](https://github.com/livekadeh/livekadeh-tunnel-releases/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Windows%20%7C%20macOS%20%7C%20iOS%20%7C%20Linux%20%7C%20MikroTik-7C4DFF?style=for-the-badge)](#client-packages--downloads)

</div>

---

**Livekadeh Tunnel** is a fast, lightweight **WireGuard client** and **ChaCha20 encrypted VPN tunnel** for **Android, Windows, macOS, iOS, Linux, and MikroTik CHR**. Use it as a full-featured replacement for the standard WireGuard app with built-in **per-app split tunneling**, **automatic Wi-Fi / mobile data reconnect**, **hotspot VPN sharing (HTTP/SOCKS5 proxy)**, **QR code and `.conf` import**, **DNS Shield**, and **anti-sanction DNS presets**.

---

## 📥 Client Packages & Downloads

<!-- DOWNLOAD_TABLE_START -->
| Platform | Engine & Architecture | Package Details | Direct Download |
| :---: | :--- | :--- | :--- |
| ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) | `arm64-v8a`, `armeabi-v7a`, `x86_64`<br>Android 7.0+ (API 24+) | **v1.9.51** (Dual Engine)<br>WireGuard + Livekadeh + Auto-Reconnect + Hotspot | [⬇️ **Download APK**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.51/LivekadehTunnel.apk) |
| ![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white) | `x86_64` (64-bit)<br>Windows 10 / 11 / Server | **v1.9.49** (Dual Engine & Hotspot)<br>WireGuard + Livekadeh Multipath + Per-App | [⬇️ **Download Portable ZIP**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.49/livekadeh_tunnel-windows-x86_64.zip)<br>[⬇️ **Standalone EXE**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.49/livekadeh_tunnel.exe) |
| ![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white) | Universal (`arm64` & `x86_64`)<br>macOS 11.0+ (Big Sur+) | **v1.9.21** (Apple `utun`)<br>One-line terminal or DMG package | [⬇️ **Download DMG**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.21/LivekadehTunnel-macOS.dmg) |
| ![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white) | `arm64` (iPhone & iPad)<br>iOS 15.0+ | **v1.9.10** (WebKit Client)<br>Anardoni, Sideloadly, TrollStore | [⬇️ **Download IPA**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.10/LivekadehTunnel.ipa) |
| ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) | `x86_64` & `aarch64`<br>Ubuntu, Debian, CentOS, Alpine | **v1.9.10** (Kernel TUN)<br>Server & CLI Client in single binary | [⬇️ **Download Tarball**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.10/livekadeh_tunnel-linux-x86_64.tar.gz) |
| ![MikroTik](https://img.shields.io/badge/MikroTik_CHR-222222?style=for-the-badge&logo=mikrotik&logoColor=white) | RouterOS v7 Container<br>`x86_64` Architecture | **v1.9.47** (Container Image)<br>Docker Hub or `.tar` import | [⬇️ **Download TAR Image**](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.47/livekadeh_tunnel-mikrotik-chr.tar)<br>[🐳 **Docker Hub Image**](https://hub.docker.com/r/livekadeh/livekadeh-tunnel) |
<!-- DOWNLOAD_TABLE_END -->

---

## 🔐 Why Use Livekadeh Tunnel as Your WireGuard Client?

Use any standard WireGuard server (Linux, MikroTik RouterOS v7, OpenWrt, Cloudflare WARP configs, or VPS) with modern client features that the official WireGuard app does not include:

| Feature | Standard WireGuard App | Livekadeh Tunnel (WireGuard Mode) |
| :--- | :---: | :---: |
| Standard `.conf` import & QR scan | ✅ | ✅ (Camera, gallery, PNG/JPG/BMP, clipboard) |
| Native `wireguard-go` & Wintun L3 VPN | ✅ | ✅ |
| Smart Wi-Fi ↔ Mobile Data auto-reconnect | Limited | ✅ (3s stabilization delay + `RECONNECTING` state) |
| Per-App split tunneling & domain/CIDR bypass | Basic | ✅ (Android & Windows WinDivert) |
| Hotspot / LAN VPN sharing (HTTP & SOCKS5 proxy) | ❌ | ✅ (No root required) |
| Anti-sanction DNS presets (Shecan, Electro, 403, Radar, Begzar) | ❌ | ✅ |
| Server-side DNS Shield (Family / Anti-Malware) | ❌ | ✅ |
| Separate active profiles per protocol | ❌ | ✅ (WireGuard & Livekadeh remembered separately) |
| Live handshake, RX/TX speed & account expiry monitor | Basic | ✅ |
| Built-in Backup / Export & In-App Auto-Update | ❌ | ✅ |

---

## ⚡ Key Highlights

- **Dual-Engine VPN (WireGuard Client + Livekadeh Tunnel):**
  - Switch between the native userspace WireGuard engine (`libwg-go`) and the ChaCha20 Livekadeh engine in one tap.
  - Import standard `.conf` files, paste raw keys, or scan QR codes from camera or gallery images.
  - Store multiple profiles with independent active memory for WireGuard and Livekadeh.
- **Automatic Network Handover Reconnect (Android v1.9.51+):**
  - Monitors Wi-Fi and mobile data changes and waits 3 seconds for the new network to stabilize.
  - Prioritizes `VALIDATED` internet connections and reconnects TCP, UDP, and WireGuard automatically.
  - Displays a live `RECONNECTING` status badge without requiring manual restart.
- **Hotspot & Local Network Proxy Sharing (Android & Windows):**
  - Share WireGuard or Livekadeh VPN connections with other phones, laptops, smart TVs, and game consoles.
  - Run an integrated HTTP, HTTPS, and SOCKS5 proxy server (ports `8080` and `1080`) without root access.
  - Monitor connected local clients with live request counters and optional transparent Root NAT tethering.
- **Per-Application Split Tunneling & Custom Routing:**
  - Route or exclude specific Android apps or Windows executables (`WinDivert` flow routing).
  - Add direct IP, CIDR, and domain bypass rules for domestic traffic.
  - Apply built-in anti-sanction DNS presets (Shecan, Electro, 403, Radar, Begzar).
- **Dual-Stack Transport (Multi-TCP & UDP Datagrams):**
  - **UDP Datagram Mode:** Low-latency ChaCha20 encryption for gaming, VoIP, and browsing.
  - **8-Lane Multi-TCP Mode:** Opens 8 parallel encrypted TCP streams to bypass single-stream ISP throttling without packet reordering.
- **Multi-User Web Management Panel & DNS Shield (Port 8444):**
  - Manage clients, resellers, bandwidth quotas, speed limits, and expiration dates from a responsive bilingual dashboard.
  - Generate instant `livekadeh://` URIs, QR codes, and WireGuard `.conf` / QR configs.
  - Enforce server-side DNS filtering (Free `1.1.1.1`, Family `1.1.1.3`, Anti-Malware `1.1.1.2`) and block DoH/DoT bypass.
- **MikroTik CHR (RouterOS v7 Container) Ready:**
  - Pull directly from Docker Hub (`livekadeh/livekadeh-tunnel:latest`) or import the `.tar` image.
  - Set `NO_NAT=1` to preserve client source IPs for MikroTik policy routing.
  - View the generated encryption key directly in the RouterOS container log.

---

## 🚀 Quick Start & Installation

### 1. Android WireGuard & Livekadeh Client (APK)

1. Download and install [LivekadehTunnel.apk (v1.9.51)](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.51/LivekadehTunnel.apk).
2. Choose **WireGuard** or **Livekadeh Tunnel** at the top of the screen.
3. Import your configuration:
   - **WireGuard:** Tap **Import** to select a `.conf` file, paste config text, or scan a QR code.
   - **Livekadeh:** Tap **Scan / Import QR Code** or paste a `livekadeh://` URI.
4. Open **Advanced Settings** to adjust MTU, DNS presets, or per-app split tunneling.
5. Tap **CONNECT**. The app reconnects automatically when switching between Wi-Fi and mobile data.
6. Use the **Hotspot Sharing** menu to share the VPN over local Wi-Fi, or add the Quick Settings Tile for 1-tap toggle.

### 2. Windows WireGuard & Livekadeh Client (EXE / ZIP)

1. Download and extract [livekadeh_tunnel-windows-x86_64.zip](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.49/livekadeh_tunnel-windows-x86_64.zip).
2. Run `livekadeh_tunnel.exe` as Administrator.
3. Click **Import** to load a `.conf` / `.json` file, paste config text, or decode a QR image (`PNG`, `JPG`, `BMP`).
4. (Optional) Enable **Per-App Routing** or **Hotspot / LAN Proxy Sharing**.
5. Click **CONNECT TUNNEL**.

### 3. MikroTik CHR Server (RouterOS v7 Container)

Pull directly from Docker Hub (`linux/amd64`):

```routeros
/container/config set registry-url=https://registry-1.docker.io
/container/add remote-image="livekadeh/livekadeh-tunnel:latest" interface=veth-livekadeh envlist="livekadeh_env" root-dir=sata1/livekadeh_app mounts=livekadeh_data start-on-boot=yes
```

*(Set `PORT=8585` to use a custom tunnel port. Set `NO_NAT=1` when using MikroTik policy routing to preserve client source IPs.)*

Or upload `livekadeh_tunnel-mikrotik-chr.tar` via WinBox Files / SFTP and run:

```routeros
/container/add file=livekadeh_tunnel-mikrotik-chr.tar interface=veth-livekadeh logging=yes
/container/start 0
```

### 4. Linux Server 1-Line Quick Install

```bash
curl -sSL https://raw.githubusercontent.com/livekadeh/livekadeh-tunnel/main/scripts/install_server.sh | sudo bash
```

Installs `livekadeh_tunnel`, enables IP forwarding, configures `systemd`, and starts the Web Management Panel on port `8444`.

### 5. macOS Client (DMG / CLI)

Download [LivekadehTunnel-macOS.dmg](https://github.com/livekadeh/livekadeh-tunnel-releases/releases/download/v1.9.21/LivekadehTunnel-macOS.dmg) or install via terminal:

```bash
curl -sL https://raw.githubusercontent.com/livekadeh/livekadeh-tunnel/main/scripts/install_macos.sh | sudo bash
```

Connect from CLI:

```bash
# Multi-TCP Mode
sudo livekadeh client -s YOUR_SERVER_IP:8443 -k YOUR_KEY -g

# UDP Datagram Mode
sudo livekadeh client -s YOUR_SERVER_IP:8443 -k YOUR_KEY -u -g
```

---

## ❓ FAQ (Frequently Asked Questions)

**Can I use Livekadeh Tunnel as a standalone WireGuard client?**  
Yes. Select the **WireGuard** tab on Android or Windows, import any standard `.conf` file or QR code, and connect to any WireGuard server.

**Does the Android app reconnect automatically when switching from mobile data to Wi-Fi?**  
Yes. Starting in **v1.9.51**, the app waits 3 seconds for the new network to stabilize, checks network validation, and reconnects WireGuard, TCP, and UDP tunnels automatically.

**How do I share my WireGuard VPN connection over a Wi-Fi hotspot?**  
Open **Hotspot Sharing** on Android or Windows to start the built-in HTTP/SOCKS5 proxy server (no root required) and connect your other devices to the displayed local IP and port.

**Does it support in-app updates?**  
Yes. Android and Windows include built-in update checks backed by this releases repository (`version.json`). CLI users on Linux and macOS can run `livekadeh_tunnel -u`.

---

## 🔎 Search Keywords

`wireguard client` • `wireguard client android apk` • `wireguard client windows` • `wireguard qr code scanner` • `wireguard split tunneling` • `wireguard hotspot sharing` • `socks5 proxy vpn` • `chacha20 vpn tunnel` • `mikrotik chr container vpn` • `anti sanction dns` • کلاینت وایرگارد اندروید • کلاینت وایرگارد ویندوز • دانلود APK وایرگارد • اشتراک گذاری وی پی ان با هات اسپات • اتصال خودکار وایرگارد • تانل میکروتیک CHR
