# HPE iLO Fan-Watch Installer

Interactive installer and systemd thermal watchdog for **HPE ProLiant Gen10/Gen11 servers**. Uses HPE's official `python-ilorest-library` (Redfish) to reduce fan noise via `Oem.Hpe.FanPercentAdjust` while keeping thermals safe.

No firmware hacks. No binary patching. Supported Redfish APIs only.

## How It Works

The service polls `https://<ILO_HOST>/redfish/v1/Chassis/1/Thermal/` and updates `FanPercentAdjust` based on monitored sensor temperatures:

| Mode | Trigger | Default `FanPercentAdjust` |
| :--- | :--- | ---: |
| **quiet** | All sensors below warning | 50 |
| **normal** | Any sensor hits warning | 25 |
| **safe** | Any sensor hits critical, or repeated Redfish failures | 0 (firmware control) |

- Higher value = quieter fan profile.
- **Escalation is instant.** De-escalation uses hysteresis to prevent fan flapping.
- **Fail-safe:** if the service stops, fans revert to firmware control.
- Reads `Temperatures[]` for monitoring, `Fans[]` for RPM reporting.

## Install

```bash
chmod +x hpe-fan-watch-installer.sh
sudo ./hpe-fan-watch-installer.sh
```

The `whiptail` wizard will:

1. Set the iLO hostname/IP.
2. Verify and pin the iLO TLS certificate (or supply a CA/PEM).
3. Create or reuse a least-privilege iLO account.
4. Check `FanPercentAdjust` support.
5. Select sensors and set warning/critical thresholds.
6. Configure poll interval, fan bias, and failure threshold (1–10).
7. Choose re-assert-on-start, revert-on-exit (default ON), and logging.

Installer auto-installs dependencies on Debian/Ubuntu, RHEL/Rocky/Fedora, and OpenSUSE Leap.

> **TLS note:** Verification is always on. Connect using a hostname/IP present in the iLO certificate's subject/SAN, or regenerate the iLO cert with the correct SAN.

## Requirements

- HPE ProLiant Gen10/Gen11 with iLO 5/6 and Redfish access.
- Endpoint `/redfish/v1/Chassis/1/Thermal/` exposing `Oem.Hpe.FanPercentAdjust`.
- Root on the host.
- Debian/Ubuntu, RHEL/Rocky, Fedora, or OpenSUSE Leap.

Installs: `whiptail`/`newt`, `curl`, `jq`, `openssl`, `python3`, `python3-pip`, `python-ilorest-library`.

## Default Sensors

Pre-selected when detected:

| Sensor | Warning | Critical |
| :--- | ---: | ---: |
| 01-Inlet Ambient | 35°C | 40°C |
| 02-CPU 1 PkgTmp | 75°C | 85°C |
| 05-Chipset | 75°C | 85°C |
| 17-BMC | 75°C | 85°C |
| 20-PCI 1 Zone | 65°C | 75°C |
| 21-M2 Zone | 60°C | 70°C |
| 22-Sys Exhaust 1 | 55°C | 65°C |

## Security

- **Verified TLS:** certificate pinned during setup; no `--insecure`.
- **Encrypted credentials:** `systemd-creds` (systemd ≥ 250) with a root-only `0400` fallback. Config contains no secrets.
- **Least privilege:** iLO account gets only Login + Configure iLO Settings.
- **Hardened unit:** `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `NoNewPrivileges`, `StateDirectory`, `WatchdogSec`.
- **Strict modes:** secrets `0400`, config `0600`.

## Current Install Management

Re-running the installer detects an existing install and offers:

| Option | Action |
| :--- | :--- |
| Reconfigure | Full setup wizard |
| Edit config | Opens in `$VISUAL` → `$EDITOR` → `nano`/`vim`/`vi`; offers restart |
| Restart service | `systemctl restart` + status |
| Show status | `hpe-fan-watch.sh --status` dashboard |
| Tail logs | `journalctl -u … -n 40 -f` |
| Uninstall | Full teardown |

Uninstall stops/disables the service, optionally deletes the iLO account, removes all installed files, reloads systemd, and optionally purges `/var/lib/hpe-fan-watch`.

## Files

| Path | Purpose | Mode |
| :--- | :--- | :--- |
| `/usr/local/sbin/hpe-fan-watch.sh` | Monitor script | `0750` |
| `/usr/local/lib/hpe-fan-watch/redfish_ctl.py` | Redfish helper | `0755` |
| `/etc/systemd/system/hpe-fan-watch.service` | systemd unit | `0644` |
| `/etc/hpe-fan-watch/config` | Config (no secrets) | `0600` |
| `/etc/hpe-fan-watch/ilo.crt` | Pinned certificate | `0644` |
| `/etc/hpe-fan-watch/ilo.cred` | Encrypted credentials | `0400` |
| `/etc/hpe-fan-watch/ilo.env` | Fallback credentials | `0400` |
| `/var/lib/hpe-fan-watch/` | State/cache | `0750` |

## CLI

```bash
# Single evaluation cycle
/usr/local/sbin/hpe-fan-watch.sh --once

# Continuous daemon (systemd)
/usr/local/sbin/hpe-fan-watch.sh --daemon

# Status dashboard
/usr/local/sbin/hpe-fan-watch.sh --status

# Evaluate and log only — no iLO writes
/usr/local/sbin/hpe-fan-watch.sh --dry-run --once
```

## Limitations

- Not an official HPE AMSD deployment.
- Requires firmware support for `Oem.Hpe.FanPercentAdjust`; iLO 4 (Gen8/Gen9) is not supported.
- Validate thermals under real workloads before rolling out aggressive noise-reduction profiles.

**Use at your own risk.** Fan profile changes affect hardware cooling.

## License

Open source. Insert your preferred license (e.g., MIT, GPLv3).

## Screenshots

<img width="755" height="462" alt="Setup" src="https://github.com/user-attachments/assets/55449ffa-6f17-4926-b116-f11352a00f65" />
<img width="755" height="403" alt="Setup2" src="https://github.com/user-attachments/assets/7f4cd0fa-5c69-480f-b749-ac8eaebd48ef" />
<img width="755" height="402" alt="Setup3" src="https://github.com/user-attachments/assets/955f9235-8923-4b9e-916e-abe5373f9c8e" />
<img width="755" height="522" alt="Setup4" src="https://github.com/user-attachments/assets/b69213b7-81a8-4d50-8788-ce7e5ee37f41" />
<img width="755" height="478" alt="Setup5" src="https://github.com/user-attachments/assets/e90dd1a6-ecd4-4cfe-a7bc-4abafd313f46" />
<img width="755" height="581" alt="Setup6" src="https://github.com/user-attachments/assets/7690fc98-4d30-4435-8fa1-e28eed6b1997" />
<img width="755" height="530" alt="Setup7" src="https://github.com/user-attachments/assets/971aafa5-ebf3-47a9-875c-a5172b330dbc" />
