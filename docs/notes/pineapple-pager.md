---
title: "Pineapple Pager"
icon: material/fruit-pineapple
draft: false
#date:
#  created: 2026-03-19
#  updated: 2026-03-29
categories:
  - hak5
  - pineapple
  - pager
  - openwrt
  - how-to
  - firewall
  - wifi
  - networking
  - home-lab
  - administration
  - wardriving
---

# :material-fruit-pineapple: Pineapple Pager

## Overview

This is a mobile wireless security device supporting WiFi (2.4,5,6GHz) and Bluetooth (BT/LE), along with local network capabilities.

Alerts allow you to use this defensively to observe attacks over the air. Hardware modules connected via USB extend the capabilities available based on what the OS supports. Many recon and testing actions that can be performed with only two radios are supported, with [custom payloads developed by the community](https://github.com/hak5/wifipineapplepager-payloads) extending capabilities over time. **This device excels at wardriving with a GPS module attached**. The only downside is the battery life, at roughly 2-3 hours of runtime on average. Plan to keep this wired or bring a battery pack.

- [Store Page](https://shop.hak5.org/products/pager)
- [Documentation](https://documentation.hak5.org/wifi-pineapple-pager)
- [Pager Kernel](https://github.com/hak5/wifipineapplepager-kernel)
- [Pager Monorepo](https://github.com/hak5/wifipineapplepager)
    - [Themes](https://github.com/hak5/wifipineapplepager-themes)
    - [Payloads](https://github.com/hak5/wifipineapplepager-payloads)
    - [Ringtones](https://github.com/hak5/wifipineapplepager-ringtones)

!!! note "Pager + FlipperZero"

    The pager complements, rather than replaces, a FlipperZero.

*These details were pulled directly from the store page for quick reference.*

=== "Connectivity"

    - **Primary WiFi**: Dual PHY 2T2R 802.11a/b/g/n/ac/ax
    - **Secondary WiFi**: Single PHY 2T2R 802.11b/g/n
    - **Bluetooth**: Bluetooth 5.2, Bluetooth 4.2 Low Energy
    - **Ethernet**: Integrated USB-C Ethernet adapter
    - **Bands**: 2.4 GHz, 5 GHz, 6 GHz

=== "Compute"

    - **CPU**: 580 MHz MIPS 24K SoC
    - **Memory**:
        - 4 GB EMMC
        - 64 MB SPI
        - 256 MB DDR2 RAM
    - **Expansion**: USB 2.0 Host

---

## Modules

[Hak5 Store Page](https://shop.hak5.org/collections/pager-mods)

| **Module** | **Notes** |
| --- | --- |
| **GPS Pro Mod** | Best connectivity, USB-C power pass-thru, may not fit in pockets. |
| **GPS Mod MK2** | Adds USB-C power pass-thru. |
| **GPS Mod MK1** | No power pass-thru, bring a USB elbow connector or cable so the USB-C port is available |
| **Mesh Mod** | No power pass-thru, bring a USB elbow connector or cable so the USB-C port is available |
| **Ethernet Mod** | No power pass-thru, bring a USB elbow connector or cable so the USB-C port is available |

---

## Usage

You're primarily using the pager one of three ways: via the display + buttons, the web UI, or over SSH + scripting.

### Essentials

- PIN: Set a pin, this partially protects physical access to the OS (earlier firmware versions didn't require it on reboot).
- Set the root password for SSH and web UI access.
- Configure client-mode and management-mode, turn them off when you don't need them.
    - When the pager is a client of a network, normal traffic is NAT'd outbound from the management network.
    - Recon **still works** even with client + management modes enabled at the same time.
- Configure recon settings like [WiGLE mode](https://documentation.hak5.org/wifi-pineapple-pager/gps#wigle-and-wardriving), 6GHz support, and adjust the BT/LE recon settings as needed.
- Connecting a mouse or keyboard gives you limited control of the UI on the display only (no shell pass-thru).

### Web UI

!!! tip "New Web UI"

    As of firmware version `v2.X.X` the web UI is incredibly rich. Plan to use this from a nearby laptop or phone if carrying the pager with you.

### OS Commands & Scripting

- [**WiFi Pineapple Pager Commands**](https://documentation.hak5.org/wifi-pineapple-pager/alert) are general system commands useful for scripting.
- [**WiFi Pineapple Commands**](https://documentation.hak5.org/wifi-pineapple-pager/wifi-pineapple-commands) control some of the built-in recon tools.

The OS is OpenWrt under the hood. With CLI access over SSH or the Virtual Pager web UI, you can easily use a keyboard for things you'd be manually typing using the pager buttons.

- [OpenWrt](./openwrt.md)
- [OpenWrt Configuration Files](https://github.com/straysheep-dev/linux-configs/tree/main/openwrt)

!!! tip "Configure WiFi client-mode with a Keyboard"

    Instead of typing the SSID and passphrase using the pager buttons, you can do this over SSH.

    ```bash
    nano /etc/config/wireless
    # Modify the SSID, encryption type, and passphrase
    wifi reload
    ```

### Firewall

The OS firewall has [its own documentation](https://documentation.hak5.org/wifi-pineapple-pager/connecting-to-the-wifi-pineapple-pager/firewall) to reference.

!!! tip "53/tcp+udp Open on 'WAN'"

    The Pager seems to leave port 53 open on the 'WAN' (public, connecting) interface to networks when in client mode. It also answers DNS queries made to this interface. This is curious, and could be fixed with an additional firewall rule block targeting the `option mark 0x4` interface group.

    - `option mark 0x2` is the USB-C interface
    - `option mark 0x3` is the Management AP interface
    - `option mark 0x4` covers all "public" or "WAN" side interfaces

    Add this block below the `Allow-Admin/SSH` and before the `Reject-Admin/SSH` blocks.

    ```conf
    config rule
        option name             'Reject-DNS'
        option src              'wan'
        option mark             '0x4'
        option proto            'tcpudp'
        option dest_port        '53'
        option target           'REJECT'
    ```

    Apply the rule change:

    ```bash
    fw4 reload
    ```

### PineAP

[PineAP Documentation](https://documentation.hak5.org/wifi-pineapple-pager/pineap)

PineAP handles all recon, open network and evil twin attacks. The key to using this system is [filtering (scoping) your targets](https://documentation.hak5.org/wifi-pineapple-pager/pineap#filters). If you understand this, everything falls into place with how the pager's built-in tools work.

!!! note "PineAP vs Everything Else"

    The primary tool to use on the pager is the PineAP. This handles everything (as of the time of writing in early 2026).

    [Recon Mode](https://documentation.hak5.org/wifi-pineapple-pager/recon) (your recon.db accumulates and persists over time, but each reboot restarts the live data in the UI)

    There's no `pineapd --help` output, but using `ps w` over an SSH connection to observe the commands passed to `pineapd` can help you see how it works.

    Tools like the aircrack-ng suite, bettercap, and mdk4 aren't available yet. Other tools like eaphammer and the various relay tools for WPA-MGT may not be able to work on the pager, but will be reviewed over time.


### Wardriving

*This is what this device was made for. Ditch the laptop and bring the pager with [NetRider](#netrider).*

Use the Pro GPS module, the MK2 GPS module, or the MK1 with a USB elbow adapter (you likely have one already if you own any Alfa USB adapters). Bring a power source or backup battery if you'll be out for more than 2 hours.

!!! tip "GPSd Baud Rate"

    *The system no longer uses GPSd, it's now a native system service, and you no longer need to set the baud rate.*

    For the GPS Mod MK1, the baud rate required was `9600`.

!!! tip "WiGLE Mode"

    - [WiFi Pineapple Command/WIGLE](https://documentation.hak5.org/wifi-pineapple-pager/wifi-pineapple-commands/wigle)
    - If WiGLE mode is on and you have a GPS lock, CSVs are written to `/root/loot/wigle/*`

[This post by Th4ntis](https://th4ntis.com/guide/2026/02/22/Pineapple-Pager-Wardriving.html) is the recommended way to war-walk indoors, by using [mobile2gps](https://github.com/hak5/wifipineapplepager-payloads/tree/master/library/user/general/mobile2gps). Your GPS module may take a while to get a lock, and may not work indoors otherwise. This payload leverages your phone's information. It does this using JavaScript, so your phone must remain on and open for this to work. A side-effect of this is your phone won't route regular traffic outbound after connecting this way, so general internet connectivity breaks. There's likely a way to fix this by adjusting the pager's DHCP settings, but this will need to be reviewed.

---

## Payloads & Themes

[Payloads](https://github.com/hak5/wifipineapplepager-payloads) are community maintained tools and applications that extend the functionality of the pager. Many are effectively official, Hak5 maintains and reviews the repo.

[Pager Themes](https://github.com/hak5/wifipineapplepager-themes) as of firmware `v2.X.X` are easier than ever to create. This is under review.

### NetRider

[NetRider](https://github.com/hak5/wifipineapplepager-payloads/tree/master/library/user/reconnaissance/NetRider) is for live wardriving with a GPS module, showing your location and discovered devices on a map in real-time.

- Yes, it's as smooth and as cool as the examples look.
- Gives you more controls over WiGLE captures on-device without the web UI or SSH.
- Connect to WiFi as a client and cache map space ahead of a drive.
- You cannot PIN lock the pager when in this mode, it takes over the display UI.

---

## External Packages

The Hak5 docs cover where and how you can and should install packages, via `opkg` or otherwise.

- [Pager: External Packages](https://documentation.hak5.org/wifi-pineapple-pager/external-packages)

The key is `/root` persists on a 4 GB EMMC storage partition. You can even point `opkg` to install there with `-d mmc`.

```bash
opkg update
opkg install -d mmc python3
```


### Tailscale

There are a few ways to do this. This section aims to pull various options together to make choosing how you want to achieve this as simple as possible.

- [OpenWrt Docs: Tailscale](https://openwrt.org/docs/guide-user/services/vpn/tailscale/start)
- [Tailscale: Static Bins Download](https://pkgs.tailscale.com/stable/#static)
- [Tailscale: Static Bins Usage](https://tailscale.com/download/linux/static)
- [Tailscale: Building Small Binaries (for OpenWrt)](https://tailscale.com/docs/how-to/set-up-small-tailscale?q=openwrt)
    - [GitHub Project (GuNanOvO/openwrt-tailscale) that automates this](https://github.com/GuNanOvO/openwrt-tailscale)


#### opkg

!!! warning "Work in Progress"

    This section is a work in progress and is not complete.

- [OpenWrt User Guide: Tailscale](https://openwrt.org/docs/guide-user/services/vpn/tailscale/start)
- [github.com/openwrt/packages/net/tailscale](https://github.com/openwrt/packages/tree/master/net/tailscale)

TODO


#### Precompiled Binaries

!!! tip "Community Payloads"

    A set of community payloads already exist to install, configure, and run Tailscale on the Pager under [library/user/remote_access](https://github.com/hak5/wifipineapplepager-payloads/tree/master/library/user/remote_access).

This option uses the [statically compiled Tailscale binaries](https://pkgs.tailscale.com/stable/#static) for generic mipsle Linux.

!!! tip "mipsle"

    `uname -m` or `cat /proc/cpuinfo` shows the Pager is MIPS 24KEc V5.5 (`mips`). This requires the [statically compiled Tailscale binary](https://pkgs.tailscale.com/stable/#static) for "mipsle" instead of just "mips". This was missed originally until building Tailscale from source. Additionally, checking things like `file /bin/bash` or `opkg print-architecture` will hint at the correct mips architecture.

    Trying the mipsle binary on the Pager confirms it works with `tailscale --help`. If you try running the plain "mips" binary, it will potentially crash the system or more likely print:

    ```bash
    ./tailscale --help
    bash: ./tailscale: cannot execute binary file: Exec format error
    ```

The following commands will connect your Pager to your Tailnet.

```bash
# Create a path under /root where tailscale will be installed and persist
mkdir /root/tailscale
cd /root
wget https://pkgs.tailscale.com/stable/tailscale_1.96.2_mipsle.tgz
wget https://pkgs.tailscale.com/stable/tailscale_1.96.2_mipsle.tgz.sha256
sha256sum tailscale_1.96.2_mipsle.tgz | grep $(cat tailscale_1.96.2_mipsle.tgz.sha256)
tar xzvf tailscale_1.96.2_mipsle.tgz --strip-components=1 -C tailscale
cd tailscale

# Create symlinks to /usr/bin/ and /usr/sbin for convenience
# These will need recreated after updating the Pager firmware
ln -sf /root/tailscale/tailscale /usr/bin/tailscale
ln -sf /root/tailscale/tailscaled /usr/sbin/tailscaled

# Proof of concept, to confirm you can connect to your Tailnet
tailscaled --state=tailscaled.state &
tailscale up --accept-dns=false --authkey <authkey>

```

To persist and configure Tailscale as a real service, we can create `tailscale.conf` and `tailscale.init` from the existing [github.com/openwrt/packages/net/tailscale/files](https://github.com/openwrt/packages/tree/master/net/tailscale/files) by modifying the paths to point to our persistent MMC storage on `/root/tailscale`.

=== "/etc/init.d/tailscale"

    The only change here is pointing the `state_file` to the Pager's MMC partition under `/root`.

    ```conf
    #!/bin/sh /etc/rc.common

    # https://github.com/openwrt/packages/blob/master/net/tailscale/files/tailscale.init

    # Copyright 2020 Google LLC.
    # Copyright (C) 2021 CZ.NIC z.s.p.o. (https://www.nic.cz/)
    # SPDX-License-Identifier: Apache-2.0

    USE_PROCD=1
    START=80

    export TS_NO_LOGS_NO_SUPPORT=true

    start_service() {
        local state_file
        local port
        local std_err std_out

        config_load tailscale
        config_get_bool std_out "settings" log_stdout 1
        config_get_bool std_err "settings" log_stderr 1
        config_get port "settings" port 41641
        # Point to the Pager's MMC partition under /root
        config_get state_file "settings" state_file /root/tailscale/tailscaled.state
        config_get fw_mode "settings" fw_mode nftables

        /usr/sbin/tailscaled --cleanup

        procd_open_instance
        procd_set_param command /usr/sbin/tailscaled

        # Starting with v1.48.1 ENV variable is required to enable use of iptables / nftables.
        # Use nftables by default - can be changed to 'iptables' in tailscale config
        procd_set_param env TS_DEBUG_FIREWALL_MODE="$fw_mode"

        # Disable logging to log.tailscale.com
        procd_append_param env TS_NO_LOGS_NO_SUPPORT=true

        # Set the port to listen on for incoming VPN packets.
        # Remote nodes will automatically be informed about the new port number,
        # but you might want to configure this in order to set external firewall
        # settings.
        procd_append_param command --port "$port"
        procd_append_param command --state "$state_file"

        procd_set_param respawn
        procd_set_param stdout "$std_out"
        procd_set_param stderr "$std_err"

        procd_close_instance
    }

    stop_service() {
        /usr/sbin/tailscaled --cleanup
    }
    ```

=== "/etc/config/tailscale"

    The only change here is pointing the `state_file` to the Pager's MMC partition under `/root`.

    ```conf
    # https://github.com/openwrt/packages/blob/master/net/tailscale/files/tailscale.conf
    config settings 'settings'
        option log_stderr '1'
        option log_stdout '1'
        option port '41641'
        # Point to the Pager's MMC partition under /root
        option state_file '/root/tailscale/tailscaled.state'
        # default to using nftables - change below to 'iptables' if still using iptables
        option fw_mode 'nftables'
    ```

Finally, allowing management via Tailscale in the [firewall rules](https://documentation.hak5.org/wifi-pineapple-pager/connecting-to-the-wifi-pineapple-pager/firewall) will tie everything together.

=== "/etc/firewall.d/admin"

    This script is called by the `hak5admin` block at the top of the `/etc/config/firewall` rules.

    We're just adding additional "bridge" and "ip" rules for the `tailscale0` interface by mimicking what's already there. `tailscale0` will be referenced as `0x5` from `mark set 0x5`.

    Here's the full script:

    ```bash
    #!/bin/bash

    nft delete table bridge ifdetect

    nft add table bridge ifdetect
    nft add chain bridge ifdetect prerouting_mangle '{type filter hook prerouting priority -150; }'

    nft add rule bridge ifdetect prerouting_mangle iifname "eth0" counter meta mark set 0x1
    nft add rule bridge ifdetect prerouting_mangle iifname "wlan0mgmt" counter meta mark set 0x3

    # group arbitrary external "client" interfaces together
    nft add rule bridge ifdetect prerouting_mangle iifname "wlan0cli" counter meta mark set 0x4
    nft add rule bridge ifdetect prerouting_mangle iifname "wwan*" counter meta mark set 0x4
    nft add rule bridge ifdetect prerouting_mangle iifname "eth1" counter meta mark set 0x4
    nft add rule bridge ifdetect prerouting_mangle iifname "tailscale0" counter meta mark set 0x5

    nft delete table ip ifdetect
    nft add table ip ifdetect
    nft add chain ip ifdetect prerouting_mangle '{type filter hook prerouting priority -150; }'
    nft add rule ip ifdetect prerouting_mangle iifname "eth0" counter meta mark set 0x1
    nft add rule ip ifdetect prerouting_mangle iifname "wlan0mgmt" counter meta mark set 0x3

    nft add rule ip ifdetect prerouting_mangle iifname "wlan0cli" counter meta mark set 0x4
    nft add rule ip ifdetect prerouting_mangle iifname "wwan*" counter meta mark set 0x4
    nft add rule ip ifdetect prerouting_mangle iifname "eth1" counter meta mark set 0x4
    nft add rule ip ifdetect prerouting_mangle iifname "tailscale0" counter meta mark set 0x5

    ```

=== "/etc/config/firewall"

    Add these two blocks just above the `Reject-Admin` / `Reject-SSH` blocks. You don't need to edit the "wan" zone because this is tied together using the option mark of `0x5` just like the USB-C and management network blocks.

    Do not include a `hak5ver` line, this is [an internal versioning option for the Pager](https://documentation.hak5.org/wifi-pineapple-pager/connecting-to-the-wifi-pineapple-pager/firewall#turning-off-the-firewall) that we can safely leave out.

    ```conf
    config rule
            option name             'Allow-Admin-Tailscale'
            option src              'wan'
            option mark             '0x5'
            option proto            'tcp'
            option dest_port        '1471'
            option target           'ACCEPT'

    config rule
            option name             'Allow-SSH-Tailscale'
            option src              'wan'
            option mark             '0x5'
            option proto            'tcp'
            option dest_port        '22'
            option target           'ACCEPT'
    ```

Enable and start the service:

```bash
chmod +x /etc/init.d/tailscale
/etc/init.d/tailscale enable
/etc/init.d/tailscale start
tailscale up --accept-dns=false --authkey <key>
```

Reload the firewall rules:

```bash
fw4 restart
```

With at least two Tailscale ACL tags, one for the Pineapple Pager, and one for your management device, you can configure access to the machine via your Tailnet over 22/tcp and 1471/tcp for both SSH and web-based access.

Once all of these steps are done you can either `ssh` or browse to your pager using its Magic DNS name.


#### Building from Source

!!! example "Cross Compiling in Go"

    Three environment variables allow you to easily cross-compile in go: `GOOS`, `GOARCH`, and `CGO_ENABLED`. Unique to mips is the `GOMIPS` env variable, allowing us to specify either `softfloat` or `hardfloat`.

    See the [go environment variable options here when building go from source](https://go.dev/doc/install/source#environment), for reference (we don't need to build go itself from source). `go tool dist list` enumerates all valid OS/ARCH combos you can pass to go for cross-compiling.

    | ENV | Description |
    | --- | --- |
    | `GOOS` | The target os (e.g. linux) |
    | `GOARCH` | The target architecture (e.g. mipsle) |
    | `CGO_ENABLED` | [Enabled for local builds, disabled for cross-compiling](https://pkg.go.dev/cmd/cgo), used in [`build_dist.sh`](https://github.com/tailscale/tailscale/blob/931fe5658610e8ba49015fd291aefcbe39f40975/build_dist.sh#L19) |
    | `GOMIPS` | Set to "softfloat" to use soft floating point. ("hardfloat" is the default) |

The following commands build Tailscale from source for mipsle.

```bash
# Install go
cd ~/Downloads
wget https://go.dev/dl/go1.26.1.linux-amd64.tar.gz
sha256sum go1.26.1.linux-amd64.tar.gz | grep -i 031f088e5d955bab8657ede27ad4e3bc5b7c1ba281f05f245bcc304f327c987a
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.26.1.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version

# Clone Tailscale, and build a single static bin for mipsle
mkdir ~/src && cd ~/src
git clone git@github.com:tailscale/tailscale.git
cd ~/src/tailscale
GOOS=linux GOARCH=mipsle GOMIPS=softfloat CGO_ENABLED=0 \
  ./build_dist.sh \
  --extra-small \
  -o tailscale.combined \
  ./cmd/tailscaled

# On the Pager, create /root/tailscale
mkdir /root/tailscale

# Move the binary to the Pager
scp tailscale.combined root@<pager-ip>:/root/tailscale/tailscale.combined

# On the Pager, create symlinks to the combined bin and run Tailscale
ln -sf /root/tailscale/tailscale.combined /usr/bin/tailscale
ln -sf /root/tailscale/tailscale.combined /usr/sbin/tailscaled
chmod +x /root/tailscale/tailscale.combined
tailscaled --state=tailscaled.state &
tailscale up --accept-dns=false --authkey <authkey>

```

Here you can repeat the same steps in the [precompiled binaries](#precompiled-binaries) section to configure Tailscale with the right firewall rules, and to run as a system service.
