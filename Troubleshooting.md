# Troubleshooting

| Problem | Solution |
|---------|----------|
| Host shows offline | Verify same network, host powered on |
| SSH icon dim | SSH not running: `sudo apt install openssh-server` |
| Can't ping hosts | Config > Debug to test connectivity |
| "No SSH hosts" | Run Check All Hosts on Home tab first |
| "Set credentials first" | Config tab > enter SSH username/password |
| Speed test empty | speedtest-cli not installed, use install prompt |
| dpkg interrupted | Actions > Maintenance > Fix dpkg |
| Update won't install | Uninstall app once (signing key change) |
| Message not showing | Host needs notify-send or zenity |
| Terminal won't connect | Check credentials, host needs SSH open |
| App installer fails | Snap apps need snapd installed on host |
| Debug shows wrong IP | Update to v1.7.2 — detects WiFi/LAN gateway correctly |
| Debug shows old version | Update to v1.7.2 — version display was fixed |
