# Remote desktop over the mesh

STUNMESH and WireGuard establish the private network. Remote desktop software provides screen capture, display and input over that network. No remote desktop host or viewer is installed or configured by these scripts.

## Choose a desktop application

| Use case | Controlled machine | Viewing device |
|---|---|---|
| Basic desktop control | macOS built-in Screen Sharing, or a compatible VNC server on Linux/Windows | [AVNC](https://github.com/gujjwal00/avnc) on Android, or another VNC viewer |
| Low-latency desktop streaming | [TailRemote](https://github.com/LewisOrton/tailremote) host on supported macOS, Windows or Wayland Linux | Browser or supported TailRemote client |

The first option can run without any extra host on macOS. TailRemote is a separate WebRTC-based application, not a VNC server or VNC tunnel. It supports custom WireGuard networks through its direct network mode; consult its [host requirements](https://tailremote.com/download) and use its private-network connection and authentication instructions. It is an optional replacement for the screen-sharing layer, not STUNMESH. Performance depends on the host, viewer, and network.

## Add an Android peer

The upstream [stunmesh-android](https://github.com/tjjh89017/stunmesh-android) app implements the VPN on Android without these shell scripts. Version [v0.4.1](https://github.com/tjjh89017/stunmesh-android/releases/tag/v0.4.1) supports the built-in OpenDHT plugin in its [tunnel editor](https://github.com/tjjh89017/stunmesh-android/blob/v0.4.1/app/src/main/java/dev/stunmesh/android/ui/TunnelEditorScreen.kt); its README's Cloudflare-only description is not exhaustive.

1. Install the signed upstream APK and create a tunnel with its own WireGuard key pair and a free mesh IP (for example, `10.66.0.3/24`).
2. Add the Mac as a peer in the app using the Mac's public key, its mesh IP as Allowed IPs (for example, `10.66.0.1/32`), and the built-in `opendht` plugin. Use the existing mesh's configured DHT proxy (the setup default is `https://dhtproxy3.jami.net`). Leave the static endpoint blank for STUNMESH discovery.
3. Add the phone's public key and IP to the Mac with `make add-peer NAME=phone IP=10.66.0.3 KEY=<phone-public-key>`, then `make restart` when a brief interruption is acceptable. See [hub mode](hub.md) for existing peers, address allocation and avoiding accidental replacement of peer configuration. Only exchange public keys; never copy another device's private key.
4. Start the Android tunnel and check that the target Mac responds over its mesh IP. The Android app occupies the system VPN slot, so another Android VPN may conflict. NAT conditions and device sleep can also affect connectivity.

## Use macOS Screen Sharing with AVNC

On the target Mac, enable [Screen Sharing](https://support.apple.com/guide/mac-help/mh11848/mac) under System Settings → General → Sharing and authorize access. If a third-party viewer needs the VNC-password option, use a distinct password, not the Mac account password. Keep the service private; do not forward TCP 5900 from the public Internet.

In AVNC, create a connection to the Mac's mesh IP and port 5900. Start STUNMESH on Android before connecting. The WireGuard channel handles encryption and peer authentication; VNC still handles desktop authentication and screen control.

```text
Android (AVNC) → STUNMESH / WireGuard → Mac Screen Sharing :5900
```

This is the simplest tested use case: Android running STUNMESH and AVNC successfully controlled a Mac with TailRemote stopped (user-reported test). No separate VNC server installation was reported. The SSH-tunneled variation below was inspected in source, not tested in that run.

### Optional: VNC through SSH

If only SSH is reachable over the mesh, enable Remote Login on the Mac and AVNC's SSH Tunnel option. On the same Mac, configure the following example:

| AVNC field | Example |
|---|---|
| VNC host and port | `127.0.0.1:5900` |
| SSH host and port | `10.66.0.1:22` |
| SSH authentication | Authorized Mac account, preferably a dedicated phone key |

The VNC destination is relative to the SSH server. AVNC opens an SSH connection, authenticates it, then creates a local port forward to the remote VNC port (see [AVNC source](https://github.com/gujjwal00/avnc/blob/master/app/src/main/java/com/gaurav/avnc/viewmodel/service/SshTunnel.kt)). Verify the server host key on first use.

```text
Android (AVNC) → STUNMESH / WireGuard → Mac SSH :22 → Mac localhost :5900
```

On another desktop peer, the existing script can similarly forward a VNC port using `make forward PORTS=5900` (and `PEER=<name>` in hub mode); point the viewer to local port 5900.

SSH forwarding is useful when the VNC port is not directly reachable but the SSH service is. It adds SSH authentication and encryption; it does not perform NAT traversal, replace STUNMESH, or improve rendering speed. If direct VNC over the encrypted mesh already works and is allowed by the host's access policy, SSH tunneling is optional.

## Safety and troubleshooting

- A mesh IP is not a public IP. Restrict desktop and SSH access to trusted peers or the intended private network; check router forwarding and IPv6 firewall rules, not just NAT. Enabling Screen Sharing can also make it reachable on the local LAN.
- Check the mesh connection first; then test the intended service (5900 for direct VNC, 22 for SSH forwarding). A successful ping does not establish desktop authorization.
- If TailRemote is used instead, start its host, grant the necessary capture/input permissions and connect in its LAN/VPN mode. Allow its required private-network traffic (web UI and WebRTC media); a single SSH TCP port forward does not carry the UDP media stream.
- Do not change the existing DHT, firewall, remote login or desktop settings solely to follow this example. Enable only the features you need.

