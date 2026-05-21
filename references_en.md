# References – "Linux Instead of Windows: 1st Edition"

> All internet sources used are recorded here centrally.
> Format: Date accessed | Chapter | URL | Title | Relevance

---

## Format Template

```
### [REF-###] Source Title
- **URL:** https://...
- **Accessed:** YYYY-MM-DD
- **Chapter:** Chapter X – Title
- **Relevance:** Why was this source used?
- **Quality:** [official docs | community | blog post | wiki]
```

---

## Entries

### [REF-001] Canonical releases Ubuntu 24.04 LTS Noble Numbat
- **URL:** https://canonical.com/blog/canonical-releases-ubuntu-24-04-noble-numbat
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Official announcement Ubuntu 24.04 LTS; Kernel 6.8, Subiquity installer, 12-year support, developer tools (.NET 8, OpenJDK 21, Rust 1.75), security features
- **Quality:** official docs

### [REF-002] Ubuntu Desktop 24.04 LTS: Noble Numbat deep dive
- **URL:** https://ubuntu.com/blog/ubuntu-desktop-24-04-noble-numbat-deep-dive
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Detailed technical overview of desktop features; GNOME, installer, ZFS/TPM encryption
- **Quality:** official docs

### [REF-003] Ubuntu release cycle
- **URL:** https://ubuntu.com/about/release-cycle
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** LTS cycle, support duration (5 years free, 12 years with Ubuntu Pro), difference between LTS and interim releases
- **Quality:** official docs

### [REF-004] Ubuntu 24.04 LTS Release Notes
- **URL:** https://discourse.ubuntu.com/t/ubuntu-24-04-lts-noble-numbat-release-notes/39890
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Complete release notes; known issues, system requirements, upgrade paths
- **Quality:** official docs

### [REF-005] Desktop Operating System Market Share Worldwide – Statcounter
- **URL:** https://gs.statcounter.com/os-market-share/desktop/worldwide
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Current global desktop market shares: Linux ~4.7% (2025), Windows ~71%, macOS ~13%
- **Quality:** Community / statistics aggregator

### [REF-006] Linux Market Share Statistics (March 2026 Report) – It's FOSS
- **URL:** https://itsfoss.com/linux-market-share/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Growth trend: 2.76% (July 2022) → 4.7% (2025), +70%; Steam gaming share 3.05%; Windows 10 EOL as migration driver
- **Quality:** Community (recognized Linux magazine)

### [REF-007] Linux kernel licensing rules – kernel.org
- **URL:** https://www.kernel.org/doc/html/v4.18/process/license-rules.html
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Linux kernel license GPL-2.0; copyleft mechanism; distinction from proprietary software
- **Quality:** official docs

### [REF-008] What is Free Software? – GNU Project / FSF
- **URL:** https://www.gnu.org/philosophy/free-sw.en.html
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Four freedoms of free software; philosophical distinction open source vs. free software; control model (user vs. vendor)
- **Quality:** official docs

### [REF-009] 13 Common Linux Myths Debunked – OSTechNix
- **URL:** https://ostechnix.com/linux-myths/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Myths: "Linux is hard to use", "no software", "only for programmers" – factual refutation
- **Quality:** Community (blog post, use with caution)

### [REF-010] These 7 Linux myths you still believe simply aren't true – XDA Developers
- **URL:** https://www.xda-developers.com/these-linux-myths-you-still-believe-simply-arent-true/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Myths about gaming, hardware compatibility, usability; current status 2025
- **Quality:** Community (recognized tech magazine)

### [REF-011] Linux Gaming Myths That Just Won't Die – How-To Geek
- **URL:** https://www.howtogeek.com/linux-gaming-myths-that-just-wont-die/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 1 – Why Linux?
- **Relevance:** Gaming myths; Proton/Wine misconceptions; anti-cheat as real limitation (not a myth)
- **Quality:** Community (recognized tech magazine)

---

## Preferred Source Categories

| Priority | Source Type | Examples |
|---|---|---|
| ★★★ | Official Documentation | ubuntu.com, docs.ubuntu.com, kernel.org |
| ★★★ | Official Project Sites | libreoffice.org, gnome.org, git-scm.com |
| ★★☆ | Technical Wikis | wiki.ubuntuusers.de, wiki.archlinux.org |
| ★★☆ | Recognized Communities | askubuntu.com, stackoverflow.com |
| ★☆☆ | Blog Posts / Tutorials | itsfoss.com, linuxize.com (use with caution) |
| ✗ | Undated / Unclear Sources | Only when no better alternative exists |

### [REF-012] Install Ubuntu Desktop – Official Installation Docs
- **URL:** https://documentation.ubuntu.com/desktop/en/24.04/tutorial/install-ubuntu-desktop/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** System requirements Ubuntu 24.04 Desktop: 25 GB storage, 8 GB USB stick; official installation procedure
- **Quality:** official docs

### [REF-013] Ubuntu Certified Hardware
- **URL:** https://ubuntu.com/certified
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Official list of certified hardware; desktops at certification.ubuntu.com/desktop; over 500 compatibility tests by Canonical
- **Quality:** official docs

### [REF-014] Ubuntu Kernel Lifecycle and HWE Stack
- **URL:** https://ubuntu.com/kernel/lifecycle
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Hardware Enablement (HWE) kernel for newer hardware; ubuntu-drivers list-oem for checking; HWE kernel 6.17 for Ubuntu 24.04
- **Quality:** official docs

### [REF-015] Dual Boot vs. Virtual Machine – MakeUseOf
- **URL:** https://www.makeuseof.com/tag/dual-boot-vs-virtual-machine/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Comparison dual boot vs. VM: performance, workflow, complexity, security; Windows must be installed before Linux (GRUB issue)
- **Quality:** Community (recognized tech magazine)

### [REF-016] Dual Boot vs. Virtual Machine – XDA Developers
- **URL:** https://www.xda-developers.com/reasons-embrace-virtual-machines-instead-dual-booting/
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Arguments for VM as entry point: no partitioning risk, easy reset, snapshots; dual boot for productive use
- **Quality:** Community (recognized tech magazine)

### [REF-017] Macrium Reflect – Status 2025
- **URL:** https://www.macrium.com/products/home
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Macrium Reflect Free discontinued since January 2024; Home version requires payment; 30-day trial available; best free alternatives: Rescuezilla / Clonezilla
- **Quality:** official product page

### [REF-018] Installation/SystemRequirements – Ubuntu Community Wiki
- **URL:** https://help.ubuntu.com/community/Installation/SystemRequirements
- **Accessed:** 2026-04-24
- **Chapter:** Chapter 2 – Preparation
- **Relevance:** Minimum requirements Ubuntu Desktop: 4 GB RAM, 25 GB storage, 2 GHz dual-core; recommended: 8 GB RAM, 50 GB storage
- **Quality:** Community Wiki (Ubuntu)

### [REF-019] Install Ubuntu Desktop – Official Tutorial Docs (Subiquity)
- **URL:** https://documentation.ubuntu.com/desktop/en/latest/tutorial/install-ubuntu-desktop/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Official step-by-step installation wizard; Subiquity installer (minimal vs. extended installation); post-install update via Software Updater; USB creation with Balena Etcher; ISO file size ubuntu-24.04.x-desktop-amd64.iso
- **Quality:** official docs

### [REF-020] Download Ubuntu Desktop
- **URL:** https://ubuntu.com/download/desktop
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Official ISO download page; Ubuntu 24.04 LTS Noble Numbat; SHA256 checksum verification recommended
- **Quality:** official docs

### [REF-021] balenaEtcher – Flash OS images to USB drives
- **URL:** https://etcher.balena.io
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Cross-platform USB creator (Windows, macOS, Linux); open source; 3-step process: select image → select USB → flash; supports ISO, IMG, ZIP; recommended tool in official Ubuntu docs
- **Quality:** official project page

### [REF-022] Rufus – Create bootable USB drives
- **URL:** https://rufus.ie
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Windows-only alternative to Balena Etcher; portable (no installation needed); UEFI/GPT and legacy BIOS/MBR support; recommended for dual-boot users with Windows as main system; currently Rufus 4.13 (Feb 2026)
- **Quality:** official project page

### [REF-023] UEFI Secure Boot – Ubuntu Security Documentation
- **URL:** https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Secure Boot fully compatible with Ubuntu 24.04; ISO contains Microsoft-signed shim; no need to disable Secure Boot; UEFI mode (not legacy/BIOS) required for Secure Boot + TPM-FDE; EFI system partition at /boot/efi
- **Quality:** official docs

### [REF-024] UEFI/SecureBoot – Ubuntu Community Wiki
- **URL:** https://wiki.ubuntu.com/UEFI/SecureBoot
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Difference UEFI vs. legacy BIOS; setting boot order in BIOS/UEFI; typical BIOS entry keys (F2, F10, Del, Esc); GRUB bootloader for dual boot; Canonical MOK key (Machine Owner Key)
- **Quality:** Community Wiki (Ubuntu)

### [REF-025] DiskSpace – Ubuntu Community Help Wiki
- **URL:** https://help.ubuntu.com/community/DiskSpace
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Partitioning recommendations: EFI 512 MB (FAT32), / at least 25 GB (EXT4), /home optionally separate, swap = RAM size (for hibernation); manual vs. automatic partitioning; UEFI systems need ESP
- **Quality:** Community Wiki (Ubuntu)

### [REF-026] Install Ubuntu 24.04 Desktop – Step by Step Guide (UbuntuHandbook)
- **URL:** https://ubuntuhandbook.org/index.php/2024/04/install-ubuntu-24-04-desktop/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Illustrated step-by-step guide with screenshots; manual partitioning in Subiquity installer; dual-boot scenario; timezone, user account, language in installer
- **Quality:** Community (recognized Linux blog)

### [REF-027] About apt upgrade and phased updates – Ubuntu Server Docs
- **URL:** https://ubuntu.com/server/docs/explanation/software/about-apt-upgrade-and-phased-updates/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 3 – Installing Ubuntu
- **Relevance:** Post-install process: `sudo apt update && sudo apt dist-upgrade`; phased updates explanation; difference apt upgrade vs. dist-upgrade; why restart after first update is recommended
- **Quality:** official docs

### [REF-028] Visual overview of GNOME – Ubuntu Help
- **URL:** https://help.ubuntu.com/stable/ubuntu-help/shell-introduction.html.en
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Official GNOME introduction: Activities button, Dash, Top Bar, application overview, workspaces; Super key as central element; hot corner top left
- **Quality:** official docs

### [REF-029] Introducing GNOME 46 – Release Notes
- **URL:** https://release.gnome.org/46/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** GNOME 46 new features (in Ubuntu 24.04): remote login via RDP, variable refresh rate (VRR), new Files global search (Ctrl+Shift+F), OneDrive integration in online accounts, reorganized settings menu (new "System" section), improved GTK 4.14 NGL renderer with better fractional scaling
- **Quality:** official docs

### [REF-030] Keyboard shortcuts – Ubuntu Help
- **URL:** https://help.ubuntu.com/stable/ubuntu-help/shell-keyboard-shortcuts.html.en
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Complete keyboard shortcut reference: Super = Activities, Super+D = show desktop, Super+L = lock, Alt+F4 = close window, Super+Tab = app switcher, screenshot shortcuts (Print, Shift+Print)
- **Quality:** official docs

### [REF-031] Keyboard navigation shortcuts – Ubuntu Desktop Documentation
- **URL:** https://documentation.ubuntu.com/desktop/en/latest/reference/keyboard-navigation-shortcuts/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Extended shortcuts including workspace navigation: Super+Page Up/Down = switch workspace; Super+Shift+Page Up/Down = move window to workspace; customizable shortcuts in Settings → Keyboard
- **Quality:** official docs

### [REF-032] Windows and workspaces – Ubuntu Help
- **URL:** https://help.ubuntu.com/stable/ubuntu-help/shell-windows.html.en
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Workspaces concept: dynamic workspaces (created/deleted as needed); move windows between workspaces; live thumbnails in overview; GNOME 46: full screen for window picker
- **Quality:** official docs

### [REF-033] Top Things to Do After Installing Ubuntu 24.04 – UbuntuHandbook
- **URL:** https://ubuntuhandbook.org/index.php/2024/04/top-things-to-do-ubuntu-24-04/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Post-install recommendations: GNOME Tweaks, Extensions Manager, Dash-to-Dock, enable Universe/Multiverse, install codecs, dock customization; Extensions Manager install as DEB (not Snap)
- **Quality:** Community (recognized Linux blog)

### [REF-034] Dash to Dock – GNOME Shell Extensions
- **URL:** https://extensions.gnome.org/extension/307/dash-to-dock/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Most popular dock extension; makes Dash permanently visible (macOS style); positioning left/bottom/right selectable; autohide, icon size, transparency configurable
- **Quality:** official project page (GNOME Extensions)

### [REF-035] Things to Do After Installing Ubuntu 24.04 – It's FOSS
- **URL:** https://itsfoss.com/things-to-do-after-installing-ubuntu-24-04/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Recommended extensions: Tray Icons: Reloaded, Just Perfection, AppIndicator; dock settings in Settings → Ubuntu Desktop; GNOME Tweaks for themes and window button position; enabling Universe repo for more packages
- **Quality:** Community (recognized Linux magazine)

### [REF-036] Printers – Ubuntu Community Help Wiki
- **URL:** https://help.ubuntu.com/community/Printers
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** Printer setup GUI: Settings → Printers → Add; CUPS as backend (localhost:631 for web interface); automatic detection of local and network printers; vendor drivers via package manager; AirPrint compatible with Apple devices
- **Quality:** Community Wiki (Ubuntu)

### [REF-037] Configure VPN connections – Ubuntu/NetworkManager Documentation
- **URL:** https://documentation.ubuntu.com/core/explanation/system-snaps/network-manager/how-to-guides/configure-vpn-connections/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 4 – Setting Up the Desktop (GNOME)
- **Relevance:** VPN via NetworkManager: OpenVPN and WireGuard supported; GUI: Settings → Network → VPN → +; import of .ovpn file; nmcli as terminal alternative; WireGuard importable via configuration file
- **Quality:** official docs

### [REF-038] Install Firefox on Linux – Mozilla Support
- **URL:** https://support.mozilla.org/en-US/kb/install-firefox-linux
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Firefox installation methods: Snap (Ubuntu default), DEB (recommended by Mozilla for Debian-based systems), Flatpak; Snap vs. DEB: DEB uses system libraries, Snap sandboxed; profile migration between installation methods; Mozilla officially recommends DEB for Ubuntu
- **Quality:** official docs

### [REF-039] ThunderSnap – Thunderbird Blog
- **URL:** https://blog.thunderbird.net/2024/04/thundersnap-why-were-helping-maintain-the-thunderbird-snap-on-linux/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Ubuntu 24.04 ships Thunderbird as Snap on the ISO; Thunderbird team maintains Snap themselves; known Snap limitations (sandbox, personal-files interface); recommendation: Snap for Ubuntu default, DEB for full system integration
- **Quality:** official docs (Thunderbird blog)

### [REF-040] Microsoft OAuth Authentication and Thunderbird 2024 – Mozilla Support
- **URL:** https://support.mozilla.org/en-US/kb/microsoft-oauth-authentication-and-thunderbird-202
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Microsoft 365 / Outlook.com in Thunderbird via IMAP + OAuth2: server outlook.office365.com, port 993, SSL/TLS, OAuth2 authentication; no app password needed; Microsoft login popup appears automatically; token is stored
- **Quality:** official docs

### [REF-041] Welcome to Thunderbird 128 "Nebula" – Thunderbird Blog
- **URL:** https://blog.thunderbird.net/2024/07/welcome-to-thunderbird-128-nebula/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Thunderbird 128 LTS (July 2024): new UI, unified folders, improved search, card view for contacts; native Exchange (EWS/MAPI) announced for upcoming 128.x version; currently IMAP+OAuth2 for Microsoft 365
- **Quality:** official docs (Thunderbird blog)

### [REF-042] Online Accounts – Ubuntu Help
- **URL:** https://help.ubuntu.com/stable/ubuntu-help/accounts.html.en
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** GNOME Online Accounts: Google (Calendar, Contacts, Email, Drive), Microsoft (OneDrive new in GNOME 46), Nextcloud, CalDAV/CardDAV; Settings → Online Accounts; OAuth token stored instead of password; integration in GNOME Calendar, Contacts, Files
- **Quality:** official docs

### [REF-043] Installing Brave on Linux – Brave
- **URL:** https://brave.com/linux/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Brave installation via apt repository (GPG-signed); automatic updates via apt; Chromium-based; built-in ad blocker, fingerprint protection; official install command: apt-key + sources + apt install brave-browser
- **Quality:** official project page

### [REF-044] Download Zoom for Linux – Zoom
- **URL:** https://zoom.us/download?os=linux
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Zoom: official .deb package for Ubuntu/Debian; download from zoom.us; dpkg installation; no official repository → update manually or use Snap; Zoom as Snap: `snap install zoom-client`
- **Quality:** official project page

### [REF-045] Download Slack for Linux – Slack
- **URL:** https://slack.com/downloads/linux
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Slack: official .deb package + apt repository for automatic updates (from Slack 4.35+); also available as Snap; official Linux client fully supported (no longer "beta" for new versions)
- **Quality:** official project page

### [REF-046] Microsoft Teams Linux discontinued – Microsoft
- **URL:** https://learn.microsoft.com/en-us/answers/questions/1641711/is-the-new-version-of-teams-available-for-ubuntu-2
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 5 – Browser, Mail, Communication
- **Relevance:** Microsoft discontinued native Teams Linux client end of 2022; recommendation: Teams as PWA (progressive web app) in browser; alternative: teams-for-linux (unofficial Electron wrapper, Snap available); Teams web version fully functional (meetings, chat, files)
- **Quality:** official docs (Microsoft)

---

## Chapter 6 – Office Work & Productivity

### [REF-047] LibreOffice 24.8 – Microsoft Office Format Compatibility
- **URL:** https://blog.documentfoundation.org/blog/2025/02/20/libreoffice-24-8-5-is-available-for-download/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** LibreOffice 24.8 (LTS): current stable version; focus on DOCX/XLSX/PPTX interoperability; Writer=Word, Calc=Excel, Impress=PowerPoint, Draw, Base, Math; macros: LibreOffice Basic ≈ VBA (partial); Calc: 1,048,576 rows like Excel, but only 1,024 columns (Excel: 16,384); complex layouts/macros may cause issues during round-trips; installation: Ubuntu repo (older version), PPA, Snap, or Flatpak
- **Quality:** official project page (Document Foundation)

### [REF-048] Microsoft 365 for the web on Linux – Browser Support
- **URL:** https://support.microsoft.com/en-us/office/which-browsers-work-with-microsoft-365-for-the-web-and-microsoft-365-add-ins-ad1303e0-a318-47aa-b409-d3a5eb44e452
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** Microsoft 365 web: works in Chrome, Firefox, Edge on Linux; no native Linux desktop client, no Wine support for Click-to-Run; office.com in browser = full access; PWA installation via Chrome/Edge possible; features limited compared to desktop app (no local macros, no full offline mode)
- **Quality:** official docs (Microsoft)

### [REF-049] PDF Tools Ubuntu 24.04 – Evince, Okular, PDF Arranger
- **URL:** https://ubuntuhandbook.org/index.php/2024/06/apps-edit-pdf-ubuntu/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** Evince: GNOME default PDF viewer (pre-installed), simple reading; Okular: viewer + annotations (highlights, notes, stamps), no content editing; PDF Arranger: move/delete/merge/split pages (GTK app, `sudo apt install pdfarranger`); LibreOffice Draw: edit PDF content (change text, images); Master PDF Editor: proprietary full-featured tool (paid for full feature set)
- **Quality:** Ubuntu community resource

### [REF-050] Joplin & Obsidian – Note-Taking Apps for Linux
- **URL:** https://joplinapp.org/help/install/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** Joplin: open source, E2E encryption, sync via Nextcloud/OneDrive/Dropbox/WebDAV, Snap (`snap install joplin-desktop`) or AppImage; Obsidian: local-first Markdown files, graph view, .deb from obsidian.md; GNOME Notes (Bijiben): simple, GNOME-integrated, pre-installed on Ubuntu; task management: GNOME To Do (simple) or Todoist PWA
- **Quality:** official project page

### [REF-051] Nextcloud Desktop Client – Ubuntu PPA Installation
- **URL:** https://linuxcapable.com/how-to-install-nextcloud-desktop-on-ubuntu-linux/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** Nextcloud Desktop Client: PPA recommended (latest stable version, better than Ubuntu repo); PPA: `ppa:nextcloud-devs/client`; installation: `sudo apt install nextcloud-desktop` (or `nautilus-nextcloud` for Nautilus integration); Snap available but community-maintained; client syncs files with any Nextcloud server; integration in Nautilus file manager (sync status icons); Windows analogy: OneDrive desktop client
- **Quality:** Linux documentation site

### [REF-052] rclone – OneDrive & Google Drive on Linux
- **URL:** https://itsfoss.com/use-onedrive-linux-rclone/
- **Accessed:** 2026-04-26
- **Chapter:** Chapter 6 – Office Work & Productivity
- **Relevance:** rclone: CLI tool for 40+ cloud providers (OneDrive, Google Drive, S3, Nextcloud...); installation: `sudo apt install rclone`; configuration: `rclone config` (interactive, OAuth2 browser login); commands: `rclone sync`, `rclone copy`, `rclone mount` (FUSE); mount as drive: files appear in file manager like a local folder; auto-mount via systemd service; Windows analogy: no direct equivalent (rclone is more powerful than OneDrive client)
- **Quality:** established Linux resource (itsfoss.com)

---

## Chapter 7 – Media Playback & Graphics

### [REF-053] Ubuntu Restricted Extras – Codecs & Microsoft Fonts
- **URL:** https://itsfoss.com/install-media-codecs-ubuntu/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** `ubuntu-restricted-extras`: MP3 (libmp3lame), H.264 (libx264), AAC, MPEG-2/-4, Microsoft TrueType fonts (Arial, Times New Roman, etc.); "restricted" = legal reasons in some countries; installation: `sudo apt install ubuntu-restricted-extras`; EULA prompt for MS fonts; GStreamer plugins (bad, ugly, good) for GNOME media player
- **Quality:** established Linux resource (itsfoss.com)

### [REF-054] PipeWire – Ubuntu 24.04 Audio Server
- **URL:** https://ubuntuhandbook.org/index.php/2024/10/configure-audio-wireplumber-ubuntu-24-04/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** PipeWire default audio server since Ubuntu 23.04 (thus 24.04); replaces PulseAudio; WirePlumber as session manager; PulseAudio API fully compatible (apps notice nothing); JACK API compatibility (pro audio without reconfiguration); advantages: lower latency, better Bluetooth codecs (aptX, LDAC, AAC), Wayland screen sharing support; no manual intervention needed
- **Quality:** official Ubuntu community resource

### [REF-055] GIMP 3.2 – Photoshop Alternative for Linux
- **URL:** https://www.gimp.org/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** GIMP 3.2 (March 2026): non-destructive editing, vector layers, improved PSD import (layer styles), GTK3; installation Ubuntu: `sudo apt install gimp` (older 2.10.x from repo) or Flatpak for 3.x (recommended); PhotoGIMP: patch for Photoshop-like UI + shortcuts; strengths: compositing, retouching, batch; weaknesses: CMYK only via plugin, no native RAW support
- **Quality:** official project page

### [REF-056] Inkscape & Darktable – Vector + RAW Development
- **URL:** https://www.darktable.org/install/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** Inkscape 1.3.2: vector graphics (Illustrator alternative), `sudo apt install inkscape`; Darktable 4.6.1 (Ubuntu repo) / 5.x (Snap/Flatpak/PPA): RAW developer + photo manager (Lightroom alternative), non-destructive; Darktable: module-based workflow (exposure, color, noise, export); no original changes; export: JPEG, TIFF, WebP, PNG
- **Quality:** official project pages

### [REF-057] VLC, Kdenlive, Audacity – Video & Audio Ubuntu
- **URL:** https://www.videolan.org/vlc/download-ubuntu.html
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** VLC: universal media player (all formats, hardware decoding), `sudo apt install vlc` or Snap; Kdenlive: video editor (Premiere Elements alternative), Snap recommended (`sudo snap install kdenlive`), timeline editing, effects, color correction; Audacity 3.4.2 (Ubuntu repo) or Snap for newer version (`sudo snap install audacity`): multi-track recording, noise reduction, exports; Windows analogies: VLC=VLC, Kdenlive=Premiere Elements/DaVinci Lite, Audacity=Audacity
- **Quality:** established Linux resource

### [REF-058] Streaming on Linux – Netflix, Widevine DRM
- **URL:** https://itsfoss.com/netflix-firefox-linux/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** Netflix, Amazon Prime, Disney+: work in Chrome (Widevine L3 built-in) and Firefox (EME enabled via settings); Widevine L3 = software DRM → max 1080p, no 4K on Linux (hardware-based L1 only on certified devices); Spotify: official Linux client via Snap (`sudo snap install spotify`) or apt repository (`spotify-client`); YouTube 4K: no DRM issue, works in Chrome/Firefox
- **Quality:** established Linux resource

### [REF-059] Spotify for Linux – Snap & APT
- **URL:** https://www.spotify.com/us/download/linux/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 7 – Media Playback & Graphics
- **Relevance:** Spotify: official Linux desktop client (complete, not beta); Snap: `sudo snap install spotify`; APT repository: `sudo apt install spotify-client` (Ubuntu 24.04 compatible, libc6 >= 2.39); same features as Windows client (download, offline, podcasts)
- **Quality:** official project page

---

## Chapter 8 – Understanding the Terminal

### [REF-060] GNOME Terminal – Ubuntu 24.04 Default Terminal
- **URL:** https://documentation.ubuntu.com/desktop/en/latest/how-to/change-the-default-terminal/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 8 – Understanding the Terminal
- **Relevance:** Ubuntu 24.04 LTS: GNOME Terminal is default terminal emulator; Ptyxis (GTK4/libadwaita, container integration) default since Ubuntu 25.04 – not relevant for 24.04; Bash = default shell on Ubuntu 24.04; open terminal: Ctrl+Alt+T or app menu; tabs, profiles, color schemes configurable in GNOME Terminal
- **Quality:** official Ubuntu documentation

### [REF-061] Linux Terminal – Basic Commands Navigation & File Management
- **URL:** https://itsfoss.com/nano-editor-guide/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 8 – Understanding the Terminal
- **Relevance:** Core navigation commands: pwd, ls, ls -la, cd, cd .., cd ~; file management: cp, mv, rm, rm -r, mkdir, touch, cat, less, head, tail; search: find, grep; system: df -h, du -sh, ps aux, top/htop; permissions: chmod, chown, sudo; help: man, --help; tab completion; arrow keys for history; Ctrl+C to abort
- **Quality:** established Linux resource

### [REF-062] Bash Pipes, Redirections – stdin/stdout/stderr
- **URL:** https://www.howtogeek.com/435903/what-are-stdin-stdout-and-stderr-on-linux/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 8 – Understanding the Terminal
- **Relevance:** stdin (0) = keyboard input; stdout (1) = normal output; stderr (2) = error messages; pipe `|`: stdout left → stdin right; `>` output to file (overwrite); `>>` append output; `<` file as stdin; `2>` redirect stderr; `2>&1` merge stdout+stderr; shorthand `|&`; command substitution: `$(command)`; variables: `VAR=value`, `echo $VAR`
- **Quality:** established Linux resource (howtogeek.com)

### [REF-063] nano & vim – Terminal Text Editor Basics
- **URL:** https://linuxize.com/post/how-to-use-nano-text-editor/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 8 – Understanding the Terminal
- **Relevance:** nano: beginner-friendly, modeless (type immediately), shortcuts shown at bottom; key shortcuts: Ctrl+O=save, Ctrl+X=exit, Ctrl+W=search, Ctrl+K=cut line, Ctrl+U=paste, Ctrl+G=help; vim: modal editor, i=insert mode, Esc=command mode, :w=save, :q=quit, :wq=save+quit, :q!=quit without saving, dd=delete line, /search=search; book recommendation: nano first, vim as outlook
- **Quality:** established Linux resource (linuxize.com)

### [REF-064] Visual Studio Code – Ubuntu 24.04 Installation
- **URL:** https://code.visualstudio.com/docs/setup/linux
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 8 – Understanding the Terminal
- **Relevance:** VS Code v1.112 (March 2026); Snap installation: `sudo snap install --classic code` (--classic needed for filesystem access); .deb installation: from code.visualstudio.com → .deb → apt repository added automatically; APT repository: Microsoft repo for automatic updates; VS Code as terminal editor bridge: integrated terminal, SSH remote, extensions (Python, Go, Rust...); Windows analogy: VS Code (identical, cross-platform)
- **Quality:** official docs (Microsoft)

---

## Chapter 9 – Installing & Managing Software

### [REF-065] APT – Ubuntu 24.04 Package Management Basics
- **URL:** https://www.techedubyte.com/apt-commands-guide-package-manager-cheat-sheet/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 9 – Installing & Managing Software
- **Relevance:** APT commands Ubuntu 24.04: `apt update`/`upgrade`/`install`/`remove`/`purge`/`autoremove`/`clean`/`autoclean`; `apt search`/`show`/`list --installed`; `apt full-upgrade` for dependency restructuring; `sudo do-release-upgrade` for LTS version change; PPA: `add-apt-repository ppa:name/ppa`; Ubuntu 24.04 sources: `/etc/apt/sources.list.d/ubuntu.sources` (deb822 format)
- **Quality:** established Linux resource

### [REF-066] Snap vs. Flatpak – Ubuntu 24.04 Comparison
- **URL:** https://itsfoss.com/flatpak-vs-snap/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 9 – Installing & Managing Software
- **Relevance:** Snap: pre-installed Ubuntu 24.04, automatic updates, AppArmor sandbox, Canonical proprietary store (snapcraft.io), slow cold start (squashfs), poor theme integration, multiple GTK copies; Flatpak: not pre-installed, `sudo apt install flatpak`, add Flathub: `flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo`, restart after setup, open source, decentralized stores, shared runtimes, faster than Snap, no admin needed for user install; recommendation: APT → Flatpak → Snap → .deb → AppImage
- **Quality:** established Linux resource (itsfoss.com)

### [REF-067] .deb and AppImage – Ubuntu 24.04 Installation
- **URL:** https://ubuntuhandbook.org/index.php/2023/10/local-deb-file-ubuntu-23-10/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 9 – Installing & Managing Software
- **Relevance:** .deb best practice: `sudo apt install ./file.deb` (resolves dependencies); alternative: `sudo dpkg -i file.deb && sudo apt install -f`; Ubuntu 24.04 App Center supports double-click on .deb; AppImage on Ubuntu 24.04: package `libfuse2t64` (not libfuse2 as in 22.04!); `chmod +x app.AppImage` → `./app.AppImage`; GUI: right-click → Properties → Permissions → enable Execute; tar.gz: `tar -xzf file.tar.gz`; binary to PATH: `~/.local/bin/` (automatically in PATH on Ubuntu 24.04)
- **Quality:** UbuntuHandbook.org + itsfoss.com

### [REF-068] Unattended-Upgrades – Ubuntu 24.04 Automatic Updates
- **URL:** https://ubuntu.com/server/docs/how-to/software/automatic-updates/
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 9 – Installing & Managing Software
- **Relevance:** unattended-upgrades pre-installed on Ubuntu 24.04; config: `/etc/apt/apt.conf.d/20auto-upgrades` with `APT::Periodic::Update-Package-Lists "1"` and `APT::Periodic::Unattended-Upgrade "1"` (daily); detailed config: `/etc/apt/apt.conf.d/50unattended-upgrades` (blacklists, reboot option); dry run: `sudo unattended-upgrade -v --dry-run`; logs: `/var/log/unattended-upgrades/`; disable: set both values to "0"
- **Quality:** official Ubuntu documentation

### [REF-069] APT Cleanup – autoremove, clean, autoclean, purge
- **URL:** https://oneuptime.com/blog/post/2026-03-02-how-to-clean-up-apt-cache-and-old-packages-on-ubuntu/view
- **Accessed:** 2026-04-27
- **Chapter:** Chapter 9 – Installing & Managing Software
- **Relevance:** `apt autoremove` → orphaned dependencies (safe, do regularly); `apt clean` → clear entire /var/cache/apt/archives/ cache; `apt autoclean` → remove only outdated .deb files; `apt purge` → package + config files; `snap remove --purge` → Snap + ~/snap/ user data; `flatpak uninstall --unused` → unused runtimes (can free several GB); `sudo apt autoremove --dry-run | grep "freed up"` → storage check
- **Quality:** established Linux resource

---

## Chapter 10 – Setting Up a Development Environment

### [REF-070] Git, SSH, GPG – Ubuntu 24.04 Developer Setup
- **URL:** https://solodev.app/setting-up-git-github-on-ubuntu-2404-lts
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 10 – Setting Up a Development Environment
- **Relevance:** Git 2.43.x on Ubuntu 24.04; `sudo apt install git`; git config global: user.name, user.email, init.defaultBranch main, pull.rebase false, core.editor; SSH keygen: `ssh-keygen -t ed25519 -C "email"`; eval "$(ssh-agent -s)" + ssh-add; GPG: gpg --full-generate-key, gpg --list-secret-keys --keyid-format LONG, git config user.signingkey + commit.gpgsign true; ssh -T git@github.com for testing
- **Quality:** community developer guide

### [REF-071] Python 3, nvm, SDKMAN – Ubuntu 24.04 Language Environments
- **URL:** https://linuxize.com/post/how-to-install-node-js-on-ubuntu-24-04/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 10 – Setting Up a Development Environment
- **Relevance:** Python 3.12 pre-installed on Ubuntu 24.04; `python3 -m venv .venv` + `source .venv/bin/activate`; pyenv: `curl https://pyenv.run | bash`; nvm v0.40.1: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash`; `nvm install --lts` → Node 22.x; `nvm use 20`, `nvm alias default`; SDKMAN: `curl -s "https://get.sdkman.io" | bash`; `sdk install java` → Temurin 21 LTS; `sdk list java`, `sdk use`, `sdk default`
- **Quality:** established Linux resource (linuxize.com)

### [REF-072] IntelliJ IDEA – Ubuntu 24.04 Installation (Snap + Toolbox)
- **URL:** https://ubuntuhandbook.org/index.php/2023/09/install-intellij-idea-2023-ubuntu/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 10 – Setting Up a Development Environment
- **Relevance:** IntelliJ via Snap: `sudo snap install intellij-idea-community --classic` / `intellij-idea-ultimate --classic`; JetBrains Toolbox (recommended for multiple IDEs): tar.gz from jetbrains.com/toolbox-app; requirement Ubuntu 24.04: `sudo apt install libfuse2t64` (Toolbox uses AppImage internally); `tar -xzf jetbrains-toolbox-*.tar.gz && ./jetbrains-toolbox`; Toolbox manages IntelliJ, PyCharm, GoLand, WebStorm; native Wayland since IntelliJ 2023.3
- **Quality:** UbuntuHandbook.org

### [REF-073] Docker Engine – Ubuntu 24.04 Official Installation
- **URL:** https://docs.docker.com/engine/install/ubuntu/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 10 – Setting Up a Development Environment
- **Relevance:** Avoid docker.io (Ubuntu repo) – use official Docker repo; remove conflicting packages; set up repo with docker.asc GPG key + /etc/apt/sources.list.d/docker.sources; `apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`; post-install: `sudo usermod -aG docker $USER` + `newgrp docker`; docker-compose v1 (Python, EOL June 2023) vs docker compose v2 (Go plugin, no hyphen); basic commands: run/ps/stop/rm/exec/logs/system prune; docker compose up -d / down
- **Quality:** official Docker documentation

### [REF-074] WSL2 vs. Native Linux – Developer Comparison
- **URL:** https://medium.com/@omid.hashemzadeh/how-to-set-up-ubuntu-24-04-for-developers-from-scratch-259810444810
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 10 – Setting Up a Development Environment
- **Relevance:** WSL2: cross-FS filesystem ~30% slower; Docker via Docker Desktop (overhead + commercial license); WSLg for GUI (limited); Microsoft kernel; native Linux: full ext4 performance, Docker directly on kernel, full Wayland integration, GPU CUDA/ROCm complete; build tools 20-40% faster; systemd native; WSL2 useful: Windows software needed simultaneously; native Linux for full-time development
- **Quality:** Medium developer guide

---

## Chapter 11 – System Administration & Networking

### [REF-075] Linux Permissions – chmod, chown, sudo, Users
- **URL:** https://ostechnix.com/linux-permissions-privileges-groups-sudo/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 11 – System Administration & Networking
- **Relevance:** Permission model: user/group/others, read(4)/write(2)/execute(1); chmod numeric (755=rwxr-xr-x, 644=rw-r--r--, 700=rwx------) and symbolic (u+x, go-w, a+r, -R); chown user:group file, chown -R; sudo -i (root shell), sudo -s; sudo -l; adduser, deluser --remove-home; usermod -aG (IMPORTANT: never omit -a!); groups/id; /etc/sudoers via visudo
- **Quality:** established Linux resource (ostechnix.com)

### [REF-076] systemd – systemctl and journalctl Ubuntu 24.04
- **URL:** https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 11 – System Administration & Networking
- **Relevance:** systemctl: start/stop/restart/reload/status; enable/disable/mask/unmask; enable --now (combines enable+start); list-units --type=service; list-unit-files; --failed; is-active/is-enabled; daemon-reload after unit file change; unit file location: /lib/systemd/system/ (vendor), /etc/systemd/system/ (custom); structure: [Unit]/[Service]/[Install]; journalctl -u service, -f, -n, --since, -b; --failed
- **Quality:** DigitalOcean tutorials

### [REF-077] UFW Firewall – Ubuntu 24.04 Setup
- **URL:** https://hostman.com/tutorials/how-to-configure-ufw-on-ubuntu-24-04/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 11 – System Administration & Networking
- **Relevance:** UFW v0.36.2 on Ubuntu 24.04 pre-installed, inactive by default; ORDER: allow SSH first, then enable; `ufw default deny incoming` + `allow outgoing`; `ufw allow ssh`/`allow 22/tcp`; `ufw allow 80/tcp`/`443/tcp`; `ufw allow 'Nginx Full'`; `ufw limit 22/tcp` (brute force protection: max 6 connections/30s); `ufw app list`; `ufw status numbered` + `ufw delete <nr>`; rules persistent across reboots
- **Quality:** Hostman tutorials

### [REF-078] SSH Server Hardening – Ubuntu 24.04
- **URL:** https://ubuntuhandbook.org/index.php/2024/09/key-remote-ssh-ubuntu/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 11 – System Administration & Networking
- **Relevance:** `sudo apt install openssh-server`; `systemctl enable --now ssh`; hardening: /etc/ssh/sshd_config: PasswordAuthentication no, PermitRootLogin no, PubkeyAuthentication yes; UBUNTU 24.04 SPECIFIC: also edit /etc/ssh/sshd_config.d/50-cloud-init.conf (overrides main config!); `sudo sshd -T | grep -E 'PasswordAuthentication|PermitRootLogin'` to validate; ssh-copy-id user@server; ~/.ssh/config for connection aliases (Host/HostName/User/IdentityFile/Port)
- **Quality:** UbuntuHandbook.org + nixCraft

### [REF-079] Backup – rsync, Timeshift, BorgBackup Ubuntu 24.04
- **URL:** https://computingforgeeks.com/borgbackup-borgmatic-linux/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 11 – System Administration & Networking
- **Relevance:** rsync: pre-installed; -avz flags (-a=archive, -v=verbose, -z=compress); --delete for mirror; --dry-run for preview; remote via SSH; cron integration; Timeshift: `sudo apt install timeshift` (Ubuntu 24.04: directly in repo); BTRFS or rsync backend; system files only, not /home; Windows analogy: System Restore; BorgBackup: `sudo apt install borgbackup`; `borg init --encryption=repokey`; `borg create repo::name-{now:%Y-%m-%d}`; deduplication (only changed 4KB blocks); `borg list`/`borg extract`/`borg delete`
- **Quality:** computingforgeeks.com

---

## Chapter 12 – When Something Doesn't Work

### [REF-080] journalctl & dmesg – Ubuntu 24.04 Log Analysis
- **URL:** https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 12 – When Something Doesn't Work
- **Relevance:** Two log systems: journald (binary, journalctl) + rsyslog (/var/log/); journalctl -b (current boot), -b -1 (previous), -f (live), -u service, -p err (error level), -xe (extended errors), -k (kernel); --since/--until; --disk-usage/--vacuum-size=500M; dmesg -T (timestamps), dmesg | grep -i error/wifi/firmware, --level err,warn; /var/log/: syslog, auth.log, kern.log, dpkg.log, apt/history.log
- **Quality:** DigitalOcean tutorials

### [REF-081] NVIDIA & WLAN Drivers – Ubuntu 24.04
- **URL:** https://ubuntuhandbook.org/index.php/2024/05/install-nvidia-ubuntu-2404/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 12 – When Something Doesn't Work
- **Relevance:** NVIDIA: GUI via Settings → Software & Updates → Additional Drivers → "proprietary, tested"; `ubuntu-drivers devices` + `ubuntu-drivers autoinstall`; manual: `apt install nvidia-driver-570`; `nvidia-smi` to verify; restart required; AMD: mostly works out of the box (amdgpu kernel driver); WLAN: `lspci | grep -i network`, `lsusb`, `dmesg | grep -i firmware`; Broadcom: `apt install bcmwl-kernel-source`; Realtek: `firmware-realtek`; Intel: `firmware-iwlwifi`
- **Quality:** UbuntuHandbook.org + linuxconfig.org

### [REF-082] Ask Ubuntu & Community Resources
- **URL:** https://askubuntu.com
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 12 – When Something Doesn't Work
- **Relevance:** Ask Ubuntu: Stack Exchange for Ubuntu, largest knowledge base; search strategy: exact error message in quotes + Ubuntu 24.04; Ubuntu Community Help Wiki: help.ubuntu.com/community; Launchpad Bugs: bugs.launchpad.net/ubuntu; man pages: `man command`, `man -k keyword`, `command --help`; man sections: 1=commands, 5=file formats, 8=system admin
- **Quality:** official community resources

### [REF-083] Broken Packages & dpkg Repair – Ubuntu 24.04
- **URL:** https://phoenixnap.com/kb/ubuntu-fix-broken-packages
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 12 – When Something Doesn't Work
- **Relevance:** dpkg lock error: cause = parallel process (unattended-upgrades); `sudo lsof /var/lib/dpkg/lock-frontend`; Ubuntu 24.04 mostly manages locks itself; broken packages: order: `dpkg --configure -a` → `apt install -f` → `apt --fix-broken install` → `apt clean && apt update`; GRUB: recovery mode → update-grub; `boot-repair` tool; network: `systemctl restart NetworkManager`; app debug: start app in terminal
- **Quality:** phoenixnap.com + digibeatrix.com

### [REF-084] Ubuntu 24.04 Troubleshooting Common Errors
- **URL:** https://techstackguide.com/troubleshooting-ubuntu-2404/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 12 – When Something Doesn't Work
- **Relevance:** Common error patterns Ubuntu 24.04: dpkg lock (wait/pkill unattended-upgr), broken packages, GRUB errors after upgrade 22.04→24.04; boot-repair; network: ip link, dhclient; app won't start: start in terminal + read error message; ldd | grep "not found" for missing libraries; Snap repair: remove --purge + reinstall; Ubuntu 24.04 specific: apt-key deprecated, no /etc/apt/trusted.gpg anymore
- **Quality:** established Linux resource

---

## Chapter 13 – Running Ubuntu Long-Term

### [REF-085] Ubuntu LTS Release Cycle and do-release-upgrade
- **URL:** https://ubuntu.com/server/docs/how-to/software/upgrade-your-release/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 13 – Running Ubuntu Long-Term
- **Relevance:** LTS every 2 years; 5 years standard support; Ubuntu Pro 12 years (free for ≤5 devices); Ubuntu 24.04 LTS: until April 2029 / April 2036 (Pro); sequential LTS upgrades only; wait for point release; `sudo apt update && apt dist-upgrade` before upgrade; `sudo do-release-upgrade`; -d flag for early access (not production); 30-60 min duration; Ubuntu Pro: `sudo pro attach <token>`, `pro status`
- **Quality:** official Ubuntu documentation

### [REF-086] AppArmor, LUKS, Security Ubuntu 24.04
- **URL:** https://mondoo.com/blog/exploring-the-latest-security-features-in-ubuntu-24-04
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 13 – Running Ubuntu Long-Term
- **Relevance:** AppArmor 4.0 in Ubuntu 24.04: pre-installed+active, new access control features; `sudo aa-status` + `aa-status | grep enforce`; LUKS: cryptsetup 2.7.0 (OPAL SEDs), enable during installation; `lsblk -o NAME,FSTYPE` → crypto_LUKS; GPG: `gpg --symmetric`/`-e -r`; KeePassXC: `apt install keepassxc`; security checklist: UFW, unattended-upgrades, AppArmor enforce, LUKS, SSH key-only
- **Quality:** mondoo.com + solodev.app

### [REF-087] Windows Compatibility: Wine, VirtualBox, Steam Proton
- **URL:** https://www.makeuseof.com/tag/dual-boot-vs-virtual-machine/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 13 – Running Ubuntu Long-Term
- **Relevance:** Dual boot: full performance, restart required; VirtualBox: `apt install virtualbox`, ~20-30% loss, 4GB+ RAM, Windows 11 needs TPM 2.0 in VM settings; Wine/Bottles: `flatpak install com.usebottles.bottles`, no VM overhead, appdb.winehq.org; Steam Proton: `apt install steam`, ~70-80% game library, protondb.com; anti-cheat (Valorant, PUBG Ranked) blocks Linux
- **Quality:** makeuseof.com + fosslinux.com

### [REF-088] Performance Monitoring Ubuntu 24.04
- **URL:** https://broexperts.com/ubuntu-system-monitoring-logs/
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 13 – Running Ubuntu Long-Term
- **Relevance:** htop: `apt install htop`, F9=kill, F10=quit; free -h; df -h; du -sh; uptime load average (>CPU cores = overloaded); vmstat 1; `apt install iotop`, `iotop -o`; systemd-analyze + systemd-analyze blame + critical-chain; vm.swappiness: default=60, SSD+≥8GB → 10 better; /etc/sysctl.conf vm.swappiness=10; sysctl -p; autostart: Settings → Startup Applications
- **Quality:** broexperts.com + fosslinux.com

### [REF-089] Ubuntu Pro – Extended Support for Free
- **URL:** https://ubuntu.com/pro
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 13 – Running Ubuntu Long-Term
- **Relevance:** Ubuntu Pro free for private use up to 5 devices; token from ubuntu.com/pro; `sudo pro attach <token>`; `pro status`; 12 years security support (Ubuntu 24.04 until 2036); Livepatch: kernel updates without restart; ESM: Extended Security Maintenance for all packages; FIPS 140-3 crypto modules; no Microsoft equivalent for free 12-year support
- **Quality:** official Ubuntu website

---

## Appendices A–E

### [REF-090] Bash Reference Manual
- **URL:** https://www.gnu.org/software/bash/manual/bash.html
- **Accessed:** 2026-04-27
- **Chapter:** Appendix A – Windows-to-Linux Command Reference
- **Relevance:** Complete Bash syntax: variables, pipes, redirections, special characters, operators (&&, ||, ;, &), wildcards, aliases; Bash as default shell Ubuntu 24.04
- **Quality:** official GNU documentation

### [REF-091] Linux Command Comparison Windows
- **URL:** https://www.geeksforgeeks.org/linux-vs-windows-commands/
- **Accessed:** 2026-04-27
- **Chapter:** Appendix A – Windows-to-Linux Command Reference
- **Relevance:** CMD vs. Bash equivalents: dir/ls, copy/cp, move/mv, del/rm, type/cat, tasklist/ps aux, ipconfig/ip addr, netstat/ss; PowerShell equivalents documented
- **Quality:** geeksforgeeks.org + ss64.com

### [REF-092] Linux Software Alternatives
- **URL:** https://alternativeto.net/platform/linux/
- **Accessed:** 2026-04-27
- **Chapter:** Appendix B – Software Equivalents
- **Relevance:** Extensive database for Linux alternatives to Windows software; ratings by category (office, graphics, development, gaming); Flatpak/Snap links; installation methods
- **Quality:** alternativeto.net community database

### [REF-093] ProtonDB Compatibility Database
- **URL:** https://www.protondb.com
- **Accessed:** 2026-04-27
- **Chapter:** Appendix B – Software Equivalents (Gaming), Appendix C – Resources
- **Relevance:** Community experience reports for Steam games under Linux Proton; ~70-80% library playable; categories: Platinum/Gold/Silver/Bronze/Borked; workarounds for specific titles
- **Quality:** Steam community, verified

### [REF-094] The Linux Command Line Book (William Shotts)
- **URL:** https://linuxcommand.org/tlcl.php
- **Accessed:** 2026-04-27
- **Chapter:** Appendix C – Recommended Resources, Appendix E – Power One-Liners
- **Relevance:** Free as PDF; Bash basics to scripts; pipe concept; text tools (grep, sed, awk, cut, sort, uniq); standard reference for Linux beginners
- **Quality:** standard reference work, open source, Creative Commons

---

## Chapter 14 – AI Tools on Linux

### [REF-095] GitHub Copilot – Official Documentation
- **URL:** https://docs.github.com/en/copilot
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 14 – AI Tools on Linux
- **Relevance:** Copilot free tier: 2,000 completions + 50 chat/month; VS Code extension ID: GitHub.copilot; JetBrains plugin ID: 17718; `code --install-extension GitHub.copilot`; Ctrl+I inline chat; Tab=accept, Alt+]/[=cycle; GitHub Education: Pro free for students
- **Quality:** official GitHub documentation

### [REF-096] Ollama – Local LLM Platform
- **URL:** https://ollama.com / https://github.com/ollama/ollama
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 14 – AI Tools on Linux
- **Relevance:** Install: `curl -fsSL https://ollama.com/install.sh | sh`; sets up systemd service; GPU auto-detection NVIDIA+AMD; models: llama3.2(3B/2GB), mistral(7B/4GB), codellama, phi4, deepseek-r1; `ollama run/list/ps`; REST API port 11434; RAM rule of thumb: billions × 0.6 = VRAM GB (4-bit quant.); NVIDIA: driver ≥531, compute ≥5.0; AMD: `HSA_OVERRIDE_GFX_VERSION=10.3.0`
- **Quality:** official Ollama documentation + itsfoss.com

### [REF-097] shell_gpt (sgpt) + aichat + aider
- **URL:** https://github.com/TheR1D/shell_gpt / https://github.com/sigoden/aichat / https://aider.chat
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 14 – AI Tools on Linux
- **Relevance:** sgpt: `pipx install shell-gpt`; `-s`=shell command, `--code`=pure code, `2>&1 | sgpt` for error analysis; aichat v0.30.0: `cargo install aichat`, 20+ providers including Ollama, `--model ollama:llama3.2`; aider: `pip install aider-chat`, works on git repo, commits automatically, works with Ollama: `--model ollama/codellama`
- **Quality:** GitHub repos + PyPI

### [REF-098] Continue.dev + Cursor IDE
- **URL:** https://continue.dev / https://cursor.com
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 14 – AI Tools on Linux
- **Relevance:** Continue.dev: open source Apache 2.0; `code --install-extension Continue.continue`; JetBrains Marketplace; connects to Ollama for local models; no vendor lock-in; Cursor: VS-Code-based; .deb from cursor.com/download; adds APT repo; `sudo dpkg -i cursor-*.deb`; Ubuntu 20.04+ supported
- **Quality:** official documentation + dev.to

### [REF-099] PyTorch + HuggingFace on Ubuntu 24.04
- **URL:** https://pytorch.org/get-started/locally / https://huggingface.co/docs/transformers/installation
- **Accessed:** 2026-04-28
- **Chapter:** Chapter 14 – AI Tools on Linux
- **Relevance:** PEP 668 Ubuntu 24.04: no direct pip into system; venv required; PyTorch CPU: `pip install torch torchvision torchaudio`; CUDA 12.4: `--index-url .../cu124`; AMD ROCm: `--index-url .../rocm6.2`; CUDA runtime included in pip package (no CUDA toolkit needed); Transformers: `pip install "transformers[torch]" datasets accelerate`; LM Studio .AppImage: `--appimage-extract-and-run` for FUSE issues
- **Quality:** official PyTorch + HuggingFace documentation
