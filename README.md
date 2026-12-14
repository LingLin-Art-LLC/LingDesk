# LingDesk

A small remote desktop in the manner of RustDesk. One window, written in Ling (`main.ling`); the engine is the
`ling-desk` crate in `../ling/crates/ling-desk`, the same code on every system.

## Platforms

| | View and control others | Share this screen | Build |
|---|---|---|---|
| Windows x86-64 | yes | yes | `ling build . --platform win` |
| Linux x86-64 | yes | yes, X11 session | `ling build . --platform lin` (on Linux) |
| Raspberry Pi 5 (Raspberry Pi OS 64-bit) | yes | yes, X11 session | `ling build . --platform pios` (on arm64 Linux) |
| macOS, Intel and Apple Silicon | yes | yes (new, not yet run on a Mac) | `ling build . --platform mac` / `macarm` (on a Mac) |
| Android 8+ | yes | no | `ling build . --platform android` |
| iOS / iPadOS | yes | no | `ling build . --platform ios` (on a Mac with Xcode) |
| LingOS x86-64 | yes | yes | `lingos/integrate.py on`, then the LingOS build |
| LingOS Raspberry Pi 5 | yes, mouse only | picture only | the same switch (new, not yet run on a Pi) |
| Web | no | no | `ling build . --platform web`; the window only, a browser has no remote desktop |
| Bootable images, `kernel` (x86-64) and `rpi` (Pi 5) | no | no | built by fu.ling-lang.org; the window only, without the remote desktop |

The build needs a `ling` with the `desk` feature, from this version of the `ling` sources or later.

## Use

Start the download for your system, or from source: `ling run main.ling`.

1. The first start makes this device's login key. A passphrase is optional.
2. On the device to be controlled: **Let others connect**. It shows a 12-digit ID and a one-time password.
   **Copy** puts either one on the clipboard.
3. On the other one: type or **Paste** the ID (or pick it under "On this network") and the password, **Connect**.
   - Leave the password empty to be accepted by hand at the other screen: Control, View only or Decline.
   - **Always allow** makes it a trusted device: from then on its key alone lets it in. Remove it in the same window.

**My machines** keeps every device that let you in. One click connects: it asks only for that device's password, or
for nothing when that device has you on Always allow. Green = sharing on this network now; `x` takes it off the list.

## On a phone

Four tabs along the bottom: **Connect**, **Machines**, **Nearby** and **This device**. The app follows the phone,
upright or sideways. To reach a computer, type the address it shows under **Let others connect**
(`Ready at ID@192.168...`, **Copy** puts it on the clipboard) and its password.

While connected, a finger is the other device's mouse; two fingers, or **Right** switched on, is the right button.
The bar at the bottom: **Leave**, zoom (1x, 2x, 3x), **Move view** (drag to move a zoomed picture), **Keys**,
**Right** and the two **Scroll** buttons.

Ctrl+Q leaves the app on LingOS; elsewhere close the window.

On LingOS with LingDesk built in: Applications > Internet > LingDesk, or over SSH `lingdesk`, `lingdesk on`,
`lingdesk off`.

## Outside your network

**Outside network** is off until you turn it on. Off: only devices with a local address (10.x, 172.16-31.x,
192.168.x, link-local, this machine) can connect, and nothing is registered with a relay. Turning it off also ends a
session that came from outside. A VPN that uses other addresses (Tailscale's 100.64.x, for one) counts as outside.

With it on there are two ways in:

1. **Directly.** LingDesk asks your router to forward the port (UPnP) and shows `Reach me: ...@address`; **Copy** gives
   `ID@address` for the other side. Without UPnP, forward TCP 21987 yourself.
2. **Through a relay**, when a direct connection is impossible (carrier NAT, a router you cannot change). Put the
   relay's address in **Relay server** on both devices and press **Set**. The relay sees only encrypted bytes.

### Setting up a relay

A relay has to be reachable by both devices: TCP **21988**.

- **On a PC you already run:** turn on **Outside network**, then **Run a relay on this device**. The router is asked
  to forward 21988. It stops when the app closes.
- **On a server:** build it from the `ling` sources with `cargo build --release -p ling-desk --bin lingdesk-relay`,
  copy it to `/usr/local/bin/`, then

      sudo cp relay/lingdesk-relay.service /etc/systemd/system/
      sudo systemctl enable --now lingdesk-relay
      sudo ufw allow 21988/tcp        # or your firewall's equivalent

## Security

| | |
|---|---|
| Device / login key | ML-DSA-87 (FIPS 204) |
| Device ID | 12 digits of an HTMT hash (`HyperTorus`, 16 MiB walk) of the public key, so look-alike IDs are costly to make; after the first contact the full key is pinned |
| Key file | XChaCha20-Poly1305 under Argon2id (19 MiB, 2 passes), then 4 HTMT walks; on LingOS also sealed by the account's keyring |
| Session | X25519 + ML-KEM-1024, both sides sign, XChaCha20-Poly1305 records |
| Passwords | one use; 5 wrong ones make a new one and lock passwords for a minute |

HTMT is an original function nobody outside has reviewed. Nothing depends on it alone: the key file is at least as
strong as Argon2id, and sign-in is plain ML-DSA-87. The protocol itself has not been audited either.

## Limits

- Windows: the primary monitor; not the lock screen or UAC prompts (and an elevated window ignores input from a
  LingDesk that is not elevated).
- Linux: sharing needs an X11 session with `libXtst`; under Wayland only XWayland windows are visible. The clipboard
  buttons need `wl-clipboard`, `xclip` or `xsel`.
- macOS: allow Screen Recording and Accessibility when asked.
- Sharing needs the app open. No sound, clipboard sync or file transfer. One controlling device at a time. Screens
  wider than 2560 go out at half size.
- Android: devices on the network may not show under "On this network"; type the ID as `ID@address`.
- LingOS: sharing starts when you open the app or say `lingdesk on`, not at boot. PrtSc is not passed on.
