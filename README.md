# VSYNC-Locker 1.0.0

Sovereign display timing protector — lock VSYNC cadence, baseline input surfaces, detect rogue overlays, and KILL trespassers.

Open-source hardened: security from host-bound secrets and integrity seals, not obscurity.

## Features

- Lock sovereign display timing (VSYNC / vblank)
- Baseline pointers, keyboards, and game controllers
- Anti-perfect-sync drift — unpredictable jitter exposes rogue overlays
- Background guard — double-click once, stays on patrol
- Foreign input detection (keyboard, control, pointer middlemen)

## Quick start (Linux)

```bash
git clone https://github.com/ZacharyGeurts/VSYNC-Locker.git
cd VSYNC-Locker
python3 lib/field-vsync-locker.py harden
python3 lib/field-vsync-locker.py install-desktop
python3 lib/field-vsync-locker.py launch
python3 lib/field-vsync-locker.py guard --status
```

Or install from a release tarball:

```bash
tar -xzf vsync-locker-1.0.0-linux-gnu-x86_64.tar.gz -C /opt/vsync-locker --strip-components=1
sudo packaging/vsync-locker/linux/install.sh
```

## Platforms

See [Releases](https://github.com/ZacharyGeurts/VSYNC-Locker/releases) for Linux, macOS, Windows, FreeBSD, and Android (Termux) packages.

## Build packages locally

```bash
bash scripts/pack-vsync-locker.sh
```

## License

See LICENSE in this repository.
