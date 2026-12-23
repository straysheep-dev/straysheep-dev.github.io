---
title: "Commands: Systems"
icon: material/keyboard
draft: true
#date:
#  created: 2025-08-24
#  updated: 2026-04-10
categories:
  - how-to
  - sysadmin
  - users
  - login
  - management
  - devops
  - logging
  - bash
  - powershell
  - reference
---


# :material-keyboard: System Administration Commands

*Useful commands for managing systems.*

<!-- more -->
---


## Linux / Unix


### General

!!! note "What's in this section?"

	These are commands you might find on any Linux, BSD, or even embedded systems.

```bash
w             # Show who's logged in, what they're doing
last | head   # List of last logged in users
```


### apt

**Essential Maintenance**

```bash
sudo apt update -q
	sudo PATH="$PATH":/usr/bin \
	DEBIAN_FRONTEND=noninteractive \
	NEEDRESTART_MODE=a \
	apt full-upgrade -y \
	-o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold'
	sudo apt autoremove --purge -yq
	sudo apt-get clean
```

!!! info "Apt Options"

    `DEBIAN_FRONTEND=noninteractive` sets apt to run without live input from a user or admin.

    `NEEDRESTART_MODE=a` is an Ubuntu-specific setting (from 22.04 LTS and later) that automatically restarts services when necessary.

    Options are `a` to auto-restart services unattended, `l` to only list services needing a restart, or `i` to prompt interactively.

    - <https://github.com/liske/needrestart/issues/109>
    - <https://github.com/liske/needrestart/blob/master/man/needrestart.1>

    Even with the previous variables set, you may be prompted to manage configuration file changes via dpkg, for example when you've modified a file and an update ships a new one. `-o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold'` will automate this.

    - <https://wiki.debian.org/AutomatedUpgrade>
    - <https://manpages.debian.org/bullseye/debconf-doc/debconf.7.en.html#Frontends>
    - <https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_module.html#parameter-dpkg_options>

**Package Review Commands**

```bash
apt-mark showauto         # Lists all packages installed automatically / by default
apt-mark showmanual       # Lists all packages YOU installed
apt-cache stats           # Show apt-cache stats
apt-cache show <pkg>      # Show all information about a package
apt-cache depends <pkg>   # Lists all dependencies of a package
apt-cache rdepends <pkg>  # Lists what package(s) depend on this one

dpkg -S <pattern>  # Search for a filename from installed packages
dpkg -l <pattern>  # List packages matching given pattern
dpkg -s <pkg>      # Report status of specified package
dpkg -L <pkg>      # List files installed to your system from package-name

```

You can also examine what a deb package will do when you install it (the install scripts and configuration files) with:

```bash
# Credit to claude-sonnet-5-5 for suggesting this.
apt-get download auditd
dpkg-deb -e auditd_*.deb ctrl/  # Review postinstall scripting, these run as *root*.
dpkg-deb -X auditd_*.deb root/  # Review the files to be installed.

```

**Package Hold Commands**

Pin all currently installed packages:

```bash
sudo apt-mark hold packer terraform vault consul nomad
```

!!! example "Package Signing Key Compromise Scenario"

    On December 5th 2026, malicious activity was observed in Hashicorp's CI systems. Signing keys, among other credentials, were assumed to be stolen (it was later determined they were not). Pinning Linux packages and any plugins / dependencies was necessary while the incident was reviewed (particularly for auto-patching systems). For example, an adversary with said keys could push malicious installer files (which execute as root) or binaries when installed on Linux systems.

    - [hcsec-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844)
    - [aikido IoCs](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)

Remove the repo; the simplest and safest option:

```bash
sudo rm /etc/apt/sources.list.d/hashicorp*
sudo rm /usr/share/keyrings/hashicorp*
sudo rm /etc/apt/keyrings/hashicorp*
```

*Optional*: Pin preference priority; write this to `/etc/apt/preferences.d/hashicorp`. Note that this does not prevent the installation of packages, it just prefers those in other repos first if they exist.

```txt
Package: *
Pin: origin apt.releases.hashicorp.com
Pin-Priority: -1
```

**OS Major Version Upgrades**

*Commands and detached systemd unit trick provided by Claude Sonnet 5.5*

!!! note "Major Versions Tested"

    The steps below were tested on:

    - amd64 Nzyme node, successfully upgrading from 22.04 LTS to 26.04 LTS
    - arm64 Nzyme tap, successfully upgrading from Debian 12 (bookworm) to 13 (trixie)

    The upgrade is slower than rebuilding in `packer`, but may be the only option in some cases. It can take roughly 30-60 minutes per major version jump.

!!! note "Detached Systemd Unit"

    This is ideal instead of a tmux session because it writes the output to the system journal and won't go away if the shell (or tmux) dies mid-upgrade.

=== "Ubuntu"

    ```bash
    # Pre-flight: apt will refuse a major version upgrade until everything is patched.
    # Optionally, hold any third party packages.
    sudo apt update && sudo apt full-upgrade -y
    sudo apt-mark hold tailscale wazuh-agent
    grep ^Prompt /etc/update-manager/release-upgrades   # want Prompt=lts
    sudo dpkg --audit
    sudo reboot
    ```

    Run the upgrade as a detached systemd unit (writes to journal).

    Read the command below; adjust it as needed based on the third-party packages you have installed.

    ```bash
    # Detached upgrade, no prompts. Edit THIRD_PARTY to the repo files you want restored.
    # Uses environment variables to dynamically handle the OS codenames.
    sudo systemd-run --unit=osupgrade --collect \
      --setenv=DEBIAN_FRONTEND=noninteractive \
      --setenv=NEEDRESTART_MODE=a \
      --setenv=OLD_CODENAME="$(. /etc/os-release; echo $VERSION_CODENAME)" \
      --setenv=THIRD_PARTY="tailscale.list" \
      bash -c '
        echo "Dpkg::Options { \"--force-confold\"; \"--force-confdef\"; };" \
          > /etc/apt/apt.conf.d/99-upgrade-noprompt
        trap "rm -f /etc/apt/apt.conf.d/99-upgrade-noprompt" EXIT
        do-release-upgrade -f DistUpgradeViewNonInteractive || exit 1
        . /etc/os-release            # now reports the new VERSION_CODENAME
        for f in $THIRD_PARTY; do
          sed -i "s/$OLD_CODENAME/$VERSION_CODENAME/g" \
            /etc/apt/sources.list.d/$f
        done
      '

    journalctl -fu osupgrade     # watch; then reboot manually when it exits 0
    ```

=== "Debian"

    Official instructions: [debian.org/releases/trixie/release-notes](https://www.debian.org/releases/trixie/release-notes/upgrading.en.html)

    This process is very similar to upgrading Proxmox major versions, you're literally pointing the apt sources to the next major version codename. This is different from Ubuntu's `do-release-upgrade` which will comment out third-party repos and handle this for you.

    ```bash
    # Pre-flight
    sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y
    sudo apt-mark hold tailscale wazuh-agent
    sudo dpkg --audit && sudo reboot
    ```

    Run the upgrade as a detached systemd unit (writes to journal).

    Read the command below; adjust it as needed based on the third-party packages you have installed.

    ```bash
    sudo systemd-run --unit=osupgrade --collect \
      --setenv=DEBIAN_FRONTEND=noninteractive \
      --setenv=NEEDRESTART_SUSPEND=1 \
      --setenv=OLD_CODENAME="$(. /etc/os-release; echo $VERSION_CODENAME)" \
      --setenv=NEW_CODENAME=trixie \
      bash -c '
        set -e
        echo "Dpkg::Options { \"--force-confold\"; \"--force-confdef\"; };" \
          > /etc/apt/apt.conf.d/99-upgrade-noprompt
        trap "rm -f /etc/apt/apt.conf.d/99-upgrade-noprompt" EXIT

        cp -a /etc/apt "/root/apt-backup-$OLD_CODENAME"

        # THIS is the step that changes releases (covers .list and .sources)
        grep -rl "$OLD_CODENAME" /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null \
          | xargs -r sed -i "s/$OLD_CODENAME/$NEW_CODENAME/g"

        apt update
        apt upgrade --without-new-pkgs -y
        apt full-upgrade -y
      '

    journalctl -fu osupgrade     # watch; reboot manually when it exits 0
    ```

When the upgrade completes, you'll want to see what errors need addressed, if anything:

```bash
systemctl status osupgrade   # want inactive, exit 0
# Determine what to do next based on the output.

# Sometimes you'll need to reconfigure a broken package install.
sudo dpkg --configure -a
sudo apt -f install

# In many cases, a reboot will resolve any package errors.
# Be sure you know you will still have (remote) access to the system after rebooting.
# For example, Tailscale is a static go binary, and the service will still come right
# back after upgrades. Check this on a test system first.
sudo systemctl reboot
```

Check the system health after reboot.

!!! note "Disabled Repos"

    Be sure to review everything under `/etc/apt/sources.list.d/` to fix any issues with third-party repos that were disabled for the upgrade.

```bash
sudo apt-mark unhold tailscale wazuh-agent
systemctl --failed
systemctl status
```

---


### dnf

!!! note "What's in this section?"

    These apply to Fedora, RHEL, Rocky, Alma, and other RPM-based systems. `dnf` is `dnf4` on older releases and `dnf5` on newer ones (Fedora 41 and later), the commands below work on both unless noted.

**Essential Maintenance**

```bash
sudo dnf upgrade --refresh -y
sudo dnf autoremove -y
sudo dnf clean all
sudo dnf needs-restarting -r    # Exit 1 means a reboot is required
```

!!! info "Dnf Options"

    `--refresh` forces the repo metadata to expire, so you're not upgrading from a stale cache.

    Unlike apt, rpm never prompts about modified config files during an upgrade. It keeps your file and writes the package's version next to it as `.rpmnew` (or saves the old one as `.rpmsave`). Review these after upgrading:

    ```bash
    sudo find /etc -name '*.rpmnew' -o -name '*.rpmsave'
    ```

    - <https://dnf.readthedocs.io/en/latest/command_ref.html>
    - <https://dnf5.readthedocs.io/en/latest/>

**Package Review Commands**

```bash
dnf repoquery --userinstalled         # Lists all packages YOU installed
dnf list --installed                  # Lists all installed packages
dnf info <pkg>                        # Show all information about a package
dnf repoquery --requires <pkg>        # Lists all dependencies of a package
dnf repoquery --installed --whatrequires <pkg>  # Lists what installed package(s) depend on this one
dnf provides <path>                   # Search repos for the package providing a file

rpm -qf <path>   # Which installed package owns this file
rpm -qi <pkg>    # Report status of specified package
rpm -ql <pkg>    # List files installed to your system from package-name
rpm -V <pkg>     # Verify installed files against the rpm database (detect changes)

dnf history                # List transactions
dnf history info <id>      # Show what a transaction changed
dnf history undo <id>      # Roll back a transaction
```

You can also examine what an rpm package will do when you install it (the install scripts and files) with:

```bash
# Credit to claude-sonnet-5-5 for suggesting this.
dnf download audit
rpm -K audit-*.rpm              # Check the signature and digests
rpm -qp --scripts audit-*.rpm   # Review install scripting, these run as *root*.
rpm -qpl audit-*.rpm            # Review the files to be installed.

# Optionally unpack it, in its own empty directory
mkdir root && cd root
rpm2cpio ../audit-*.rpm | cpio -idm
```

!!! note "DNF Plugins"

    On `dnf4`, `dnf download` and `dnf versionlock` come from `dnf-plugins-core` and `python3-dnf-plugin-versionlock`. On `dnf5` they are built in or ship with `dnf5-plugins`.

    For example, you'll be prompted with the command to install the missing plugin if you don't have it already:

    ```bash
    dnf versionlock list
    No such command: versionlock. Please use /usr/bin/dnf --help
    It could be a DNF plugin command, try: "dnf install 'dnf-command(versionlock)'"

    # This will resolve the missing plugin.
    sudo dnf install 'dnf-command(versionlock)'
    ```

**Package Hold Commands**

Pin currently installed packages:

```bash
sudo dnf versionlock add packer terraform vault consul nomad
dnf versionlock list

# Remove the hold
sudo dnf versionlock delete packer terraform vault consul nomad
sudo dnf versionlock clear
```

Remove a third-party repo; the simplest and safest option:

```bash
ls /etc/yum.repos.d/
sudo rm /etc/yum.repos.d/hashicorp.repo
sudo rpm -qa 'gpg-pubkey*'    # Imported signing keys are tracked by rpm
sudo rpm -e <gpg-pubkey-name> # Remove the key for the repo you removed
```

**OS Major Version Upgrades**

*Commands provided by Claude Sonnet 5.5*

!!! warning "Not Yet Tested Here"

    These steps follow the upstream docs and have not been run against the systems in these notes. Verify on a test system first.

=== "Fedora"

    [Official instructions](https://docs.fedoraproject.org/en-US/quick-docs/upgrading-fedora-offline/).

    ```bash
    # Pre-flight.
    sudo dnf upgrade --refresh -y
    sudo reboot

    # Download the new release.
    sudo dnf system-upgrade download --releasever=<N>

    # Reboot into the offline upgrade, requires a console not just SSH.
    sudo dnf offline reboot         # DNF5 on Fedora 41 or later.
    sudo dnf system-upgrade reboot  # DNF4 on Fedora 40 and earlier.
    ```

    The upgrade runs from a minimal boot environment, so you'll need console access, not just SSH.

=== "RHEL / Rocky / Alma"

    In-place major version upgrades may not be supported depending on the OS. Rocky for example is like this. Read the vendor's documentation for the exact versions you are moving between.

---


### snap

!!! info "Expanded Notes"

    See the [existing note dedicated to snap](./snap.md).

!!! tip "Snap Author Verification"

    When searching for packages with `snap find`, verified authors and publishers have a `✓` in their name. These accounts have been trusted by the snap project maintainers.

Update all snaps, or a specific snap `[package]`:

```bash
sudo snap refresh [package]
```

Revert a snap package to a previous version, if an update broke functionality:

```bash
# Get all versions available
snap list <package-name> --all

# Refresh to another version
sudo snap refresh <package-name> --revision=<number>
```

Pin the package version indefinitely, until the issue is fixed:

```bash
# Apply the hold
sudo snap refresh --hold <package-name>

# Remove the hold
sudo snap refresh --unhold <package-name>
```

---


### Systemd

**Systemd Commands**

> systemd-analyze may be used to determine system boot-up performance statistics and retrieve other state and tracing information from the system and service manager, and to verify the correctness of unit files. It is also used to access special functions useful for advanced system manager debugging.

```bash
systemd-analyze security [<unit>]  # Reviews sandbox settings of units, calculates risk score
```

**Systemd `*ctl` Commands**

- **Pattern:** all `*ctl` tools share `status`, `list`, and tab-completion on unit/resource names.
- Some commands use `--json=[short|pretty]` (hostnamectl, networkctl, etc) or `-o json` (journalctl) to dump the output to JSON
- Some commands use `--no-pager` to dump results to stdout instead of a pager
- Add `-l` to most commands to avoid truncated output.

`systemctl` - Service/unit management

```bash
systemctl status [<unit>|<pid>]  # Runtime status + latest journal logs
systemctl list-units [--failed]  # List units systemd has loaded in memory
systemctl list-timers            # All timers in memory, ordered by next run time
systemctl cat <unit>             # Cat the systemd unit file
systemctl show <unit>            # Shows low-level properties of units
systemctl is-active <unit>       # Returns true if the unit is active
systemctl is-enabled <unit>      # Returns true if the unit is enabled
systemctl is-failed <unit>       # Returns true if the unit has failed
```

`journalctl` - Log viewer

```bash
journalctl -b [<id>]             # Show logs from "BOOT_ID=<id>" or current boot if none
journalctl -u <unit> -f          # Tail a systemd service unit in real time
journalctl --since "10 min ago"  # Search by time
journalctl -p err                # Show errors only
journalctl <args>  --no-pager    # Print to stdout, not to a pager
journalctl <args>  -o json       # JSON output
```

`hostnamectl` - System hostname data

```bash
hostnamectl                       # Show hostname and device details (virtualization, chassis info, etc)
hostnamectl hostname <hostname>   # Set the hostname
hostnamectl <args> --json=pretty  # JSON output
```

`networkctl` - systemd-networkd status (only complete if networkd is running)

```bash
networkctl                       # Overview
networkctl status [<iface>]      # Overview + details
networkctl reload                # Reload .netdev and .network files
```

`resolvectl` - DNS data (only sees systemd-resolved and resolvconf info)

```bash
resolvectl status                # Show DNS settings currently in effect
resolvectl statistics            # DNSSEC status, resolution and validation stats
resolvectl query <hostname>      # Can use --type= or --class= to resolve records
resolvectl flush-caches          # Flush all local caches
```

`timedatectl` - Timezone, NTP data

```bash
timedatectl status                # Current time, timezone, NTP sync status
timedatectl list-timezones        # Lists all available timezone options
timedatectl set-timezone <tz>     # Sets timezone
timedatectl set-ntp <true|false>  # Enable or disable existing time synchronization service
```

`loginctl` - Session/user/seat management

```bash
loginctl list-sessions           # List current sessions
loginctl show-session <id>       # Show details of a session
loginctl lock-session <id>       # Locks a session
loginctl unlock-session <id>     # Unlocks a session
loginctl terminate-session <id>  # Kills all processes and deallocates resources of a session
```

`coredumpctl` - Retrieve and process core dumps

```bash
coredumpctl list                 # Lists a table of core dumps captured in the journal
coredumpctl info <pid|exe>       # Show details about <pid|exe>'s last core dump
coredumpctl debug <exe>          # Invoke gdb on <exe>'s last core dump
```

`machinectl` - VM / container management (sudo apt install systemd-containers)

```bash
machinectl list                  # List all active machines
machinectl list -o json          # JSON output
machinectl shell <machine>       # Open an interactive shell within <machine>
machinectl status <machine>      # Shows runtime status and journal log of <machine>
```

---


### Xorg

!!! warning "TODO"

	Mirror Wayland commands here if possible


### Wayland

Wayland and modern Linux systems may use systemd-logind to handle sessions and power / suspend decisions. `acpid` may still be present on some systems, but is more of a legacy component that's been replaced by `logind`.

Confirm you're on wayland:

```bash
echo $XDG_SESSION_TYPE
```

Get a list of sessions:

```bash
loginctl session-status
```

Dump the system's default session configuration:

```bash
loginctl show-session
```

List all system power action inhibitors; in other words, what-does-what when a poweroff / suspend / or hibernate request takes place.

```bash
systemd-inhibit --list
```
