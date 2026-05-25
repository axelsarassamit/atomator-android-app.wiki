## Release History

| Version | Changes |
|---------|---------|
| v1.7.2 | **Debug screen fix**: version now shows real app version (was hardcoded 1.2.19); default test IP now resolves to WiFi/LAN gateway (was picking cellular interface on Android); SSH scan extended to full 1-100 range with parallel 500ms connections |
| v1.7.1 | **SSH fix**: reverted to the v1.4.6 approach (`echo "pass" | sudo -S bash -c "cmd"` via `client.run()`) — base64 and stdin-injection rewrites both broke SSH; original approach confirmed working |
| v1.7.0 | **Performance sub-menu**: all performance settings (CPU governor, compositing, Bluetooth, CUPS, Avahi, THP, I/O scheduler, Plymouth, SSD TRIM, swappiness, RAM cache, temperatures) consolidated in one dialog with enable/disable buttons; **App installer**: Firefox and Chrome added (now 12 apps); standalone Firefox/Chrome cards removed |
| v1.6.3 | **SSH fix**: rewritten sudo handling using stdin injection |
| v1.6.2 | **UI fix**: buttons and content no longer hidden behind Android system navigation bar on edge-to-edge devices |
| v1.6.1 | **SSH hotfix**: robust sudo wrapper using base64 encoding |
| v1.6.0 | **App installer** (10-app catalog with install/remove), **Performance section** (CPU governor, RAM cache, swappiness, temperatures, compositing, Bluetooth) |
| v1.5.0 | **Job tracking** (duration, active banner), **DNS change** dialog, password confirm, sudo toggle, copy output, empty-state screens, last-seen times, lint clean |
| v1.4.6 | Fix send message shell syntax |
| v1.4.5 | Fix send message: runs as SSH user |
| v1.4.4 | Fix send message: wall + zenity + notify-send |
| v1.4.2 | Fix Firefox install, dpkg fix on remove |
| v1.4.0 | **Group selector**: choose ALL or specific group |
| v1.3.13 | Auto-fix dpkg before all apt commands |
| v1.3.12 | Cross-distro commands, clean output |
| v1.3.11 | Fix speedtest, cross-distro compatible |
| v1.3.10 | Fix WOL build crash |
| v1.3.9 | Only run on SSH-ready hosts |
| v1.3.8 | **Progress bars** on all actions |
| v1.3.7 | **Smart host resolution** (hostname, DNS, MAC vendor) |
| v1.3.6 | Report a Problem screen |
| v1.3.5 | In-app user manual |
| v1.3.4 | Persistent signing (seamless updates) |
| v1.3.0 | **SSH Terminal** |
| v1.2.24 | Accessible status badges |
| v1.2.22 | SSH indicator per host |
| v1.2.15 | Debug / network test screen |
| v1.2.6 | Version rollback |
| v1.2.0 | **In-app updates** |
| v1.1.0 | Per-host credentials, WOL |
| v1.0.0 | Initial release |
