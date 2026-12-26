---
draft: false
#date:
#  created: 2019-07-15
#  updated: 2025-12-14
categories:
  - links
  - resources
---

# :material-book-open-page-variant-outline: Resources

Information, compiled for easy reference.

!!! abstract "CI/CD Your Notes"

    This set of links and notes has been my longest running note file, originally started back in cherrytree before making its way to this page.

    The idea has been to create a searchable location pointing to each of these things, sorted by category, and with notes around them. This is currently a work in progess as entries need to be reformatted and updated as they move from my notes onto this page.

<!-- more -->


## :material-toolbox: Utilities

This section contains various tools that will eventually be split into their own sections. For now, they're referenced simply as utilities because of their unique use or value.

??? info "rustdesk"

	An open source, robust remote desktop alternative, has desktop and mobile clients and is designed for self-hosting.

	This was [covered by Network Chuck](https://www.youtube.com/watch?v=EXL8mMUXs88) as an alternative to every other remote desktop option out there.

	- <https://github.com/rustdesk/rustdesk>

??? question "unfurl"

	> Unfurl takes a URL and expands ("unfurls") it into a directed graph, extracting every bit of information from the URL and exposing the obscured. It does this by breaking up a URL into components, extracting as much information as it can from each piece, and presenting it all visually.

	Discovered in [this SANS diary](https://isc.sans.edu/forums/diary/Unfurl%20v2025.02%20released/31716/). This tool has both a local web interface and a command line option for viewing the data returned.

	- <https://github.com/obsidianforensics/unfurl>

??? example "bubbletea"

	> The fun, functional and stateful way to build terminal apps. A Go framework based on The Elm Architecture. Bubble Tea is well-suited for simple and complex terminal applications, either inline, full-window, or a mix of both.

	- <https://github.com/charmbracelet/bubbletea>

??? bug "Dangerzone"

	> Take potentially dangerous PDFs, office documents, or images and convert them to a safe PDF.
	>
	> Dangerzone works like this: You give it a document that you don't know if you can trust (for example, an email attachment). Inside of a sandbox, Dangerzone converts the document to a PDF (if it isn't already one), and then converts the PDF into raw pixel data: a huge list of RGB color values for each page. Then, outside of the sandbox, Dangerzone takes this pixel data and converts it back into a PDF.

	- <https://github.com/freedomofpress/dangerzone>

	List of features (from the README):

	- Sandboxes don't have network access, so if a malicious document can compromise one, it can't phone home
	- Sandboxes use gVisor, an application kernel written in Go, that implements a substantial portion of the Linux system call interface.
	- Dangerzone can optionally OCR the safe PDFs it creates, so it will have a text layer again
	- Dangerzone compresses the safe PDF to reduce file size
	- After converting, Dangerzone lets you open the safe PDF in the PDF viewer of your choice, which allows you to open PDFs and office docs in Dangerzone by default so you never accidentally open a dangerous document

??? question "magika"

	> Magika is a novel AI powered file type detection tool that relies on the recent advance of deep learning to provide accurate detection. Under the hood, Magika employs a custom, highly optimized Keras model that only weighs about a few MBs, and enables precise file identification within milliseconds, even when running on a single CPU.

	- <https://github.com/google/magika>

??? info "topgrade"

	Discovered on [Paul's Security Weekly #864](https://securityweekly.com/psw-864). topgrade is a way to "upgrade all the things" on a Linux system. This includes apt/dnf, snap, flatpak, LVFS / firmware, and so on.

	- <https://github.com/topgrade-rs/topgrade>

??? info "Terramaid"

	> A utility for generating Mermaid diagrams from Terraform configurations.

	- <https://github.com/RoseSecurity/Terramaid>


??? abstract "FileCloud Community Edition"

	The Community Edition is the free tier of the enterprise version, without certain enterprise features. It's geared towards home labs and personal use, while giving you expierence with the FileCloud platform.

	Uniquely, FileCloud has an MSI installer for deployment on Windows servers / desktops, and allows you to mount folders as network drives.

	Discovered on [NetworkChuck's video on Building your Own Cloud](https://www.youtube.com/watch?v=xBIowQ0WaR8).

	- <https://ce.filecloud.com/>

??? abstract "NextCloud"

	A community driven, free and open source, self-hosted cloud solution.

	Discovered on [Network Chuck's video on Building your Own Cloud](https://www.youtube.com/watch?v=xBIowQ0WaR8). The steps demonstrated for the docker install seem to be the easiest way to get setup in a lab environment that can move to "production" use for a home user.

	- <https://github.com/nextcloud>

??? info "opkssh"

	Discovered on the [SANS ISC Daily Stormcast, Monday March 31st episode in 2025](https://isc.sans.edu/podcastdetail/9386).

	> opkssh is a tool which enables ssh to be used with OpenID Connect allowing SSH access management via identities like alice@example.com instead of long-lived SSH keys. It does not replace ssh, but rather generates ssh public keys that contain PK Tokens and configures sshd to verify the PK Token in the ssh public key. These PK Tokens contain standard OpenID Connect ID Tokens. This protocol builds on the OpenPubkey which adds user public keys to OpenID Connect without breaking compatibility with existing OpenID Provider.
	>
	> Currently opkssh is compatible with Google, Microsoft/Azure and Gitlab OpenID Providers (OP). If you have a gmail, microsoft or a gitlab account you can ssh with that account.

	- <https://github.com/openpubkey/opkssh>

??? info "Etcher"

	> Etcher is a powerful OS image flasher built with web technologies to ensure flashing an SDCard or USB drive is a pleasant and safe experience. It protects you from accidentally writing to your hard-drives, ensures every byte of data was written correctly, and much more. It can also directly flash Raspberry Pi devices that support USB device boot mode.

	Etcher is one of the two go-to GUI-based imaging utilities for creating bootable media (the other being Rufus), with Etcher's main difference from Rufus being that it works across Windows macOS and Linux.

	- <https://github.com/balena-io/etcher>

	Supported OS's:

	- Linux; most distros; Intel 64-bit.
	- Windows 10 and later; Intel 64-bit.
	- macOS 10.13 (High Sierra) and later; both Intel and Apple Silicon.

??? info "Rufus"

	> Rufus is a utility that helps format and create bootable USB flash drives.

	Rufus is possibly the best imaging utility if you're on Windows, allowing you to not only flash external media with any image file you have available, but with the options to customize Windows images during the process. All features are [listed in the README](https://github.com/pbatard/rufus#features).

	- <https://github.com/pbatard/rufus>

	Rufus also has [extensive documentation on its security model](https://github.com/pbatard/rufus/wiki/Security), from how it does what it does, to verifying signatures and how this works in Windows world, in a way that is useful and meaningful to a user. The concepts are not exclusive to Rufus.

??? example "etl2pcapng"

	> This tool enables you to view ndiscap and pktmon packet captures with Wireshark. Due to performance problems with the other popular packet capture method (WinPcap, which was included with older versions of Wireshark), these inbox tools should be preferred.

	- <https://github.com/microsoft/etl2pcapng>

	Here's how you can use this, taken from the README:

	> "pktmon" is implemented as an integral part of the Windows operating system. It's capable of capturing packets in many components of the operating system, giving full visibility into the life of the packet as it traverses the system. A capture can be collected with:
	>
	> ```cmd
	> pktmon start --capture
	> <repro>
	> pktmon stop
	> ```
	>
	> "ndiscap" which is implemented as an ETW trace provider. A capture can be collected with:
	>
	> ```cmd
	> netsh trace start capture=yes report=disabled
	> <repro>
	> netsh trace stop
	> ```

??? example ":material-radio-tower: Meshtastic"

	See the dedicated [Meshtastic note](./notes/meshtastic.md).

??? tip "Tailscale"

	[Tailscale is a mesh network overlay built on Wireguard](https://tailscale.com/blog/how-tailscale-works). It's incredibly modern, and user friendly. Their control plane handles all connections, which you can define as ACL rules for granular control over what-talks-to-what, while the hosts themselves are completely firewalled off from their local networks. There's also TLS and certificate-based capabilities that make this great for a home lab as well as real network deployments.

	- <https://tailscale.com/docs>
	- <https://tailscale.com/download>
	- [Linux Installer Script](https://github.com/tailscale/tailscale/blob/main/scripts/installer.sh)

	**Go Fork**

	Tailscale is written in go, and the devs maintain their own fork of go for building Tailscale release binaries: <https://github.com/tailscale/go/>

	**Tailscale Developer Community**

	[github.com/tailscale-dev](https://github.com/tailscale-dev) is the home for expirimental ideas and projects related to Tailscale. For example the Blog post on [how to install Tailscale on a SteamDeck](https://tailscale.com/blog/steam-deck), is now an installer script: [github.com/tailscale-dev/deck-tailscale](https://github.com/tailscale-dev/deck-tailscale).

??? tip "sudo-rs"

	> A memory safe implementation of sudo and su.

	[Ubuntu is adopting `sudo-rs` by default in 25.10](https://discourse.ubuntu.com/t/adopting-sudo-rs-by-default-in-ubuntu-25-10/60583), see also this post from the [Trifecta Tech Foundation (maintainers)](https://trifectatech.org/blog/memory-safe-sudo-to-become-the-default-in-ubuntu/).

	- <https://github.com/trifectatechfoundation/sudo-rs>

??? info "printf"

	At a certain point, Claude-as-a-linter suggested researching `printf` usage over `echo`. I knew linpeas did this, likely for portability (but I wasn't ready to relearn how to print text in shell scripts at the time). As it turns out, the IEEE / Open Group have this documented for both [printf](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/printf.html), and [echo](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html#). [ShellCheck SC2059](https://www.shellcheck.net/wiki/SC2059) also demonstrates *how* to use `printf` safely and effectively.

	The gist is, `echo -e "My variable: $var"` is not portable across all POSIX systems, and *can* open you to escape and argument injection. `printf 'My variable: %s\n' "$var"` safely separates the format string (e.g. the `%s` and `\n` in `'My variable: %s\n'`) from the variables and data (`"$var"`).

	Proof of concept argument and escape injection:

	```bash
	BLUE="\033[01;34m"
	RESET="\033[00m"
	var="-e"

	# Does not interpret the escape chars
	$ echo ${BLUE}BLUE${RESET}
	\033[01;34mBLUE\033[00m

	# When unquoted, word splits -e into a CLI option which enables escape sequences
	$ echo $var ${BLUE}BLUE${RESET}
	BLUE

	# Double quotes prevent this, but echo is still less portable than printf
	# Be sure to quote all echoed strings
	$ echo "$var ${BLUE}BLUE${RESET}"
	-e \033[01;34mBLUE\033[00m
	```

	How far does this go? [Weaponizing Plain Text: ANSI Escape Sequences as a Forensic Nightmare](https://www.youtube.com/watch?v=opW_Q7jvSbc) by [STOK](https://www.youtube.com/@STOKfredrik) is a condensed view of some forms these attack paths can take. Also referenced is the proof-of-concept by [David Leadbeater](https://github.com/dgl) targeting a number of CVEs in terminal emulators to [escape a Kubernetes cluster](https://github.com/dgl/houdini-kubectl-poc).

	So the question I wanted to answer is, *what's the best way to handle printing text with variables where we don't always have total control over the variable values?*

	Here's what ShellCheck recommends. Keep in mind the Unix utility `printf` is not exactly the same as the C `printf()`. In the Unix utility, `%s` is used to handle the input as plain string data. `%b` is unique (as in it's not part of the ISO C standard), it's added to the `printf` utility solely to handle backslash escapes. This gives you control over which variables to interpret in what way.

	Example using `printf` instead of `echo`:

	```bash
	BLUE="\033[01;34m"
	RESET="\033[00m"

	VAR="BLUE"

	echo -e "This variable is ${BLUE}${VAR}${RESET}"
	printf "This variable is %b%s%b\n" "${BLUE}" "${VAR}" "${RESET}"
	```

	That's it. They're processed in sequence, similar to python's positional parameters.

??? info "eget"

	> The best way to easily get pre-built binaries for your favorite tools.

	*Note that this project hasn't been updated in a while, but could be a good point of reference for fetching arbitrary artifacts.*

	A single CLI tool that downloads and extracts the right pre-built binary from a GitHub repo's releases for your OS and architecture, verifying the SHA-256 checksum along the way. Works directly against `owner/repo` shorthand, direct URLs, or local files, with per-tool defaults configurable via a TOML file.

	- <https://github.com/zyedidia/eget>

	Notable features:

	- Automatic OS/architecture detection
	- SHA-256 checksum verification for downloaded assets
	- TOML config file for per-tool install targets
	- GitHub API token support for higher rate limits
	- Asset filtering when a release has multiple binaries

	Supported OS's: Linux, macOS (darwin), Windows, NetBSD, OpenBSD, FreeBSD, Android, illumos, Solaris, Plan9.

	Architectures: amd64, i386, arm, arm64, riscv64.

## :material-note-text: Note Taking

The best advice I've heard about note taking is 1) it should work for you, and 2) it should export to a common format like Markdown so you can move to another notes platform easily. This can be multiple apps, or just one. It's whatever works best for you and the goals you have.

??? note "Standard-Notes"

	> Standard Notes is an end-to-end encrypted note-taking app for digitalists and professionals. Capture your notes, files, and life's work all in one secure place.

	It works across all major platforms, desktop and web, using end-to-end encrypted syncing through their servers to all of your devices. Robust markdown formatting, a secrets vault, and even limited spreadsheet capability for paid subscriptions. Standard Notes is one of the most security and privacy focused of the various note taking applications, making efforts to function similar to a password manager with how it handles memory and data on-device.

	You could also self-host the client and server components, using tailscale to safely access it from your endpoints.

	- <https://standardnotes.com/>
	- <https://github.com/standardnotes/app>
	- License: AGPL-3.0

??? note "Obsidian"

	Perhaps the most popular notes application for infosec professionals and developers (as of the time of writing this). Obsidian features robust note taking and visualization capabilities through linking notes and creating a graph of how they relate. It works using markdown files saved to your device. Paid plans include end-to-end encrypted note sync.

	- <https://obsidian.md/>
	- <https://github.com/obsidianmd>

??? note "Joplin"

	> Joplin is a free, open source note taking and to-do application, which can handle a large number of notes organised into notebooks. The notes are searchable, can be copied, tagged and modified either from the applications directly or from your own text editor. The notes are in Markdown format. The notes can be securely synchronised using end-to-end encryption with various cloud services including Nextcloud, Dropbox, OneDrive and Joplin Cloud.

	This application is often referenced in relation to note taking for pentesting courses and certifications. It's fairly easy to install and functions entirely offline by default.

	- <https://github.com/laurent22/joplin>
	- License: AGPL-3.0-or-later

??? note "Notion"

	Notion is a note taking platform. Desktop apps are available but you can use it entirely through the web application. It is possibly the most feature-rich note taking platform available. If your subscription includes the AI component, it's practical and immediately usable out of the box.

	These notes are not end-to-end encrypted, and may not be the best option without an enterprise subscription if your notes include customer data.

	- <https://www.notion.com/>

??? note "Cherrytree"

	> A hierarchical note taking application, featuring rich text and syntax highlighting, storing data in either a single file (xml or sqlite) or multiple files and directories.

	This is often available by default in Kali Linux and frequently referenced in relation to note taking for pentesting courses and certifications.

	Primarily supports Windows and Linux (snap and flatpaks are available too).

	- <https://github.com/giuspen/cherrytree>
	- License: GPL-3.0


### Documentation Building

??? warning "mkdocs-material"

	Possibly the most popular documentation builder, there are a number of organization and projects that have built their static site or documentation using mkdocs-material (including this one).

	> Write your documentation in Markdown and create a professional static site for your Open Source or commercial project in minutes - searchable, customizable, more than 60 languages, for all devices.

	- <https://github.com/squidfunk/mkdocs-material/>
	- <https://squidfunk.github.io/mkdocs-material/>

	**Deprecation Notice (2025)**

	To summarize, mkdocs-material is built on top of mkdocs. mkdocs itself has an uncertain enough future, that the mkdocs-material team has opted to build Zensical to replace mkdocs as a core dependancy.

	> MkDocs must be considered a supply chain risk, since it's unmaintained since August 2024. It has seen no releases in over a year and is accumulating unresolved issues and pull requests. These developments have forced us to cut our ties to MkDocs as a dependency.

	- [Maintenance Mode Notice](https://github.com/squidfunk/mkdocs-material/issues/8523)
	- [Zensical Announcement and Reasoning Behind the Decisison](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)

??? tip "Zensical"

	> A modern static site generator built by the creators of Material for MkDocs
	>
	> Write your documentation in Markdown and create a professional static site for your Open Source or commercial project in minutes - searchable, customizable, more than 60 languages, for all devices.

	Zensical's performance for real-time editing and its search improvements have made this migration a priority. It also understands nearly all settings and configurations that mkdocs-material does (as of December 2025, only the blog feature was missing) so the migration was easy. It also created an opporunity to restructure parts of the site that were "stuck" due to the way the blog plugin worked.

	- <https://zensical.org/docs/get-started/>
	- <https://github.com/zensical/zensical>
	- [Mkdocs-Material Compatability](https://zensical.org/compatibility/)
	- [Feature Roadmap](https://zensical.org/about/roadmap/)
	- [Feature Parity Table](https://zensical.org/compatibility/features/)


### Diagrams

??? note "draw.io"

	> draw.io and our online editor are the leading solutions for web based sketching and diagramming functionality. You can use our online editor with various storage platforms, and offline with our standalone desktop app.
	>
	> As a security-first diagramming app for teams, we provide the diagramming functionality - you choose where to keep your diagram data. There are many different integrations with other platforms and applications, including Atlassian Confluence Cloud and Jira Cloud, Google applications, GitHub, Microsoft applications, Notion and more. Unofficial integrations are available for many other platforms and tools.

	- <https://www.drawio.com/>
	- <https://github.com/jgraph/drawio>
	- <https://github.com/jgraph/drawio-desktop>

	> draw.io Desktop is designed to be completely isolated from the Internet, apart from the update process. This checks github.com at startup for a newer version and downloads it from an AWS S3 bucket owned by Github. All JavaScript files are self-contained, the Content Security Policy forbids running remotely loaded JavaScript.

	**Mermaid Diagram Support**

	draw.io can generate and ingest Mermaid diagrams from the toolbar with `+`, `Mermaid...`.

??? note "Miro"

	A real-time collaborative online whiteboard and brainstorming platform for teams. Great for visuals, note-taking, diagrams, meetings, and ideation.

	- <https://miro.com/>

??? note "tldraw"

	A digital whiteboard and infinite canvas. You can use the publicly accessible version for free, with or without an account. Self-hosting is also possible.

	- <https://www.tldraw.com/>
	- <https://github.com/tldraw/tldraw>

**Tips**

??? info "Markdown Syntax Highlighting"

	- [GitHub: Basic Writing and Formatting](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
	- [GitHub: Creating and Highlighting Codeblocks](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks#syntax-highlighting)
	- [github-linguist: Supported Languages](https://github.com/github-linguist/linguist/blob/main/lib/linguist/languages.yml)


### Screen Capture & Recording

??? info "OBS"

	TODO

??? info "asciinema"

	Records terminal sessions to small text files (`.cast`) instead of video, so playback text stays selectable.

	- <https://docs.asciinema.org/>
	- <https://github.com/asciinema/asciinema>

	```bash
	asciinema rec demo.cast
	asciinema play demo.cast
	```

??? info "agg"

	Converts asciinema `.cast` files to animated GIFs, useful for READMEs where the web player can't be embedded.

	- <https://github.com/asciinema/agg>
	- <https://docs.asciinema.org/manual/agg/>

	```bash
	agg demo.cast demo.gif
	```

	NOTE: `agg` does not appear to be available in apt and must be pulled from the GitHub release page.

??? info "vhs"

	> Write terminal GIFs as code for integration testing and demoing your CLI tools.

	- <https://github.com/charmbracelet/vhs>

	Creates plaintext `.tape` files (similar to asciinema) and has the ability to convert them to various output formats.


## :octicons-terminal-16: Terminals & Shells

??? info "ghostty"

	Fast, feature rich, native terminal emulator.

	This tool was mentioned on Daniel Miessler's [UL NO. 463](https://newsletter.danielmiessler.com/p/ul-463).

	- <https://ghostty.org/>
	- <https://github.com/ghostty-org/ghostty>

??? info "sh"

	TODO

??? tip "bash"

	`bash` is possibly the most universal *nix shell out there. It's the default on numerous Linux distributions next to `sh` (which is actually `dash` in most cases) and `zsh`.

	---

	:material-hook: **Bash Traps**

	Run cleanup or handler code when a script exits, fails, or receives a signal.

	*This section was drafted by Claude Sonnet 5.5 and then manually adjusted + tested for reference.*

	A trap registers a command string to run when a signal or shell event fires.

	```bash
	trap '<commands>' <event> [<event>...]   # Set a trap; e.g. cleanup a file if a script exits
	trap -p [<event>]                        # Print current traps tied to this shell (threat hunting)
	trap -l                                  # List signal names/numbers available in the running kernel
	```

	**Quote with Single Quotes**

	Single quotes defer variable expansion until the trap *fires*. Double quotes expand when the trap is *defined*.

	```bash
	f=/tmp/a
	trap "rm $f" EXIT    # Expands now: always removes /tmp/a
	trap 'rm "$f"' EXIT  # Expands at exit: removes whatever $f is then
	```

	**Events**

	*See `man bash` > `SHELL BUILTIN COMMANDS` > `trap`.*

	| Event                      | Fires when                                         | Shell      |
	| -------------------------- | -------------------------------------------------- | ---------- |
	| `EXIT` (or `0`)            | The shell is about to terminate, for any reason    | bash, sh   |
	| `SIGINT` `SIGTERM` `SIGHUP`| Ctrl-C, `kill`, terminal hangup                    | bash, sh   |
	| `ERR`                      | A command returns nonzero (same rules as `set -e`) | bash only  |
	| `DEBUG`                    | Before every simple command                        | bash only  |
	| `RETURN`                   | A function or sourced script finishes              | bash only  |

	*`EXIT`/`0` is the unique entry here, while not listed in `trap -l` it's supported everywhere.*

	What **triggers** `EXIT`:

	- Reaching the end of the script
	- An explicit `exit N`
	- `set -e` aborting on a failed command
	- Most catchable signals (`SIGINT`, `SIGTERM`, `SIGHUP`), see the caveat below

	What **doesn't**:

	- `SIGKILL` / `SIGSTOP` (uncatchable), power loss, kernel panic
	- `exec`, because the shell process is replaced
	- Subshells, where traps are reset: `( ... )`, `$( ... )`, and pipeline segments

	**Common Patterns**

	Temp file or directory cleanup:

	```bash
	tmp=$(mktemp -d)
	trap 'rm -rf "$tmp"' EXIT
	```

	Temporary config that must not outlive the script:

	```bash
	echo 'Dpkg::Options { "--force-confold"; };' > /etc/apt/apt.conf.d/99-noprompt
	trap 'rm -f /etc/apt/apt.conf.d/99-noprompt' EXIT
	```

	Report where a script failed (with `set -E`, `ERR` is inherited by functions and subshells):

	```bash
	set -Eeuo pipefail
	trap 'echo "failed: line $LINENO: $BASH_COMMAND" >&2' ERR
	```

	Stack multiple cleanups by using one function, since a second `trap ... EXIT` **replaces** the first:

	```bash
	cleanup() {
		rm -f "$lockfile"
		rm -rf "$tmp"
	}
	trap cleanup EXIT
	```

	Trace every command as it runs:

	```bash
	trap 'echo "+ $BASH_COMMAND" >&2' DEBUG
	```

	**Security Notes**

	*Traps are a persistence and detection surface.*

	- **Triage**: run `trap -p` in a suspicious interactive shell to see what's hooked.
	- **Persistence**: a `trap ... DEBUG` or `trap ... EXIT` in `~/.bashrc`, `~/.bash_logout`, or `/etc/profile.d/*` runs code on every command or logout. `PROMPT_COMMAND` is a similar hook.
	- **Detection**: monitor those dotfiles with Wazuh FIM (syscheck), and alert on writes outside of expected config management runs.
	- **Hardening Scripts**: in privileged scripts, set traps *before* creating temp files or config drop-ins, so you can clean them up safely, and use `mktemp` instead of predictable paths in `/tmp`.

??? tip "zsh"

	TODO

??? info "cmd.exe"

	TODO

??? info "PowerShell"

	TODO

??? tip "Termius"

	> Termius is a modern SSH client designed for productivity and collaboration. Connect securely to remote infrastructure with just one click from any device and collaborate with your team in an encrypted cloud vault.

	The is the ideal way to have a remote shell natively on iOS.

	- <https://termius.com/index.html>
	- <https://docs.termius.com/>

	[**Biometric Key Storage on iOS**](https://docs.termius.com/keychain/ssh-keys-and-certificates#generate-biometric-key-1)

	- Biometric keys, or keys generated and stored in the encrypted enclave require *you* to unlock them to use them
	- Monitor logins [via a webhook or similar](https://github.com/straysheep-dev/alert-service) and system activity with auditd, sysmonforlinux, or an EDR like Wazuh
	- Enable Privacy Report on iOS and monitor the Termius network connections

## :octicons-browser-16: Web Browsers

!!! abstract "Overview"

	These notes were consolidated here from existing utilities built to deploy them:

	- [straysheep-dev/linux-configs/web-browsers](https://github.com/straysheep-dev/linux-configs/tree/main/web-browsers)
	- [straysheep-dev/ansible-configs](https://github.com/straysheep-dev/ansible-configs)

??? example ":simple-googlechrome: Chromium"

	> Chromium is an open-source browser project that aims to build a safer, faster, and more stable way for all Internet users to experience the web.

	- <https://www.chromium.org/chromium-projects/>
	- [Clone, build, and run (there are no release binaries)](https://www.chromium.org/developers/how-tos/get-the-code/)
	- [Download Test Builds](https://www.chromium.org/getting-involved/download-chromium/)
	- [Chromium Extensions (web store for developers)](https://developer.chrome.com/docs/extensions)
	- [Blog](https://blog.chromium.org/)
	- [Chromium Security](https://www.chromium.org/Home/chromium-security/) (Core principles, FAQs, technologies, bug reports, and more)
	- [OpenSCAP Configuration Guide](https://static.open-scap.org/ssg-guides/ssg-chromium-guide-stig.html)

	Canonical maintains the [Chromium Snap package](https://snapcraft.io/chromium), it's usually only a few days behind on the latest patches from Chrome upstream.

	---

	**Install Chromium**

	```bash
	sudo dnf install -y snapd
	snap download chromium
	sudo snap ack ./chromium_<version>.assert
	sudo snap install ./chromium_<version>.snap

	sudo mkdir -p /etc/chromium-browser/policies/managed
	sudo mkdir -p /etc/chromium-browser/policies/recommended
	```

??? tip ":simple-googlechrome: Chrome"

	Google Chrome is likely the most ubiquitous browser currently in use.

	- <https://www.google.com/chrome/>
	- <https://chromeenterprise.google/>
	- [Policy Templates](https://chromeenterprise.google/policies/)
		- [Linux Policy Quick-start Guide](https://www.chromium.org/administrators/linux-quick-start/)
		- [Official deb/rpm packages](https://www.google.com/linuxrepositories/) and [policy directories](https://support.google.com/chrome/a/answer/9027408?hl=en)
		- [Chromium Snap package](https://snapcraft.io/chromium)
		- Snap package policy directories [1](https://bugs.launchpad.net/ubuntu/+source/chromium-browser/+bug/1714244), [2](https://forum.snapcraft.io/t/auto-connecting-the-system-files-interface-for-the-chromium-snap/20245)
	- [Chrome Web Store](https://chromewebstore.google.com/category/extensions)
	- [Blog](https://cloud.google.com/blog/products/chrome-enterprise/)
	- [Release Notes](https://support.google.com/chrome/a/answer/7679408/)
	- [Chromium Security](https://www.chromium.org/Home/chromium-security/) (Core principles, FAQs, technologies, bug reports, and more)
	- [Security Notices & CVE List](https://chromereleases.googleblog.com/)
	- [Version History](https://en.wikipedia.org/wiki/Google_Chrome_version_history)
	- [OpenSCAP Configuration Guide](https://static.open-scap.org/ssg-guides/ssg-chromium-guide-stig.html)

	---

	**Install Chrome**

	```bash
	echo "### THIS FILE IS AUTOMATICALLY CONFIGURED ###
	# You may comment out this entry, but any other modifications may be lost.
	deb [arch=$(dpkg --print-architecture)] https://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list

	wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
	if ! (apt-key list | grep '4CCA 1EAF 950C EE4A B839  76DC A040 830F 7FAC 5991'); then echo "BAD SIGNATURE" && exit; else echo OK; fi
	if ! (apt-key list | grep 'EB4C 1BFD 4F04 2F6D DDCC  EC91 7721 F63B D38B 4796'); then echo "BAD SIGNATURE" && exit; else echo OK; fi

	sudo apt update && \
	sudo apt install -y google-chrome-stable

	# https://support.google.com/chrome/a/answer/9027408?hl=en
	sudo mkdir -p /etc/opt/chrome/policies/managed
	sudo mkdir -p /etc/opt/chrome/policies/recommended
	```
	[Key Signatures](https://www.google.com/linuxrepositories/)

	```
	cat /etc/apt/trusted.gpg.d/google-chrome.gpg | gpg
	gpg: WARNING: no command supplied.  Trying to guess what you mean ...

	pub   dsa1024/0xA040830F7FAC5991 2007-03-08 [SC]
		Key fingerprint = 4CCA 1EAF 950C EE4A B839  76DC A040 830F 7FAC 5991
	uid                             Google, Inc. Linux Package Signing Key <linux-packages-keymaster@google.com>
	sub   elg2048/0x4F30B6B4C07CB649 2007-03-08 [E]
	pub   rsa4096/0x7721F63BD38B4796 2016-04-12 [SC]
		Key fingerprint = EB4C 1BFD 4F04 2F6D DDCC  EC91 7721 F63B D38B 4796
	uid                             Google Inc. (Linux Packages Signing Authority) <linux-packages-keymaster@google.com>
	sub   rsa4096/0x1397BC53640DB551 2016-04-12 [S] [expired: 2019-04-12]
	sub   rsa4096/0x6494C6D6997C215E 2017-01-24 [S] [expired: 2020-01-24]
	sub   rsa4096/0x78BD65473CB3BD13 2019-07-22 [S] [expires: 2022-07-21]
	sub   rsa4096/0x4EB27DB2A3B88B8B 2021-10-26 [S] [expires: 2024-10-25]
	```

	---

	[**Chrome Profiles**](https://support.google.com/chrome/a/answer/11198768?hl=en)

	> Creating different Chrome profiles lets users switch between their managed account and their other Google accounts, such as personal or test accounts, without signing out each time. No data or content is shared between profiles.

	Chrome profiles work similar to Firefox Containers.

	However, tabs from different profiles cannot exist in the same Chrome window. A new, separate window is created for each Chrome profile you launch a session with.

	Settings specific to installed extensions that you'd like to replicate in other profiles will need to be exported from a current profile, and imported into the other profile(s) extension(s). Each newly created profile launches with all of the policies (and extensions to be installed) applied, as if it was the first launch.

	---

	**[Guest](https://chromeenterprise.google/policies/?policy=BrowserGuestModeEnabled) and [Incognito Modes](https://chromeenterprise.google/policies/?policy=IncognitoModeAvailability)**

	These are recommended to be disabled to prevent opening browser sessions without extensions that you may want to always be active.

	If you want to modify these settings:

	```json
	{
		"BrowserGuestModeEnabled": false,    // change to true
		"IncognitoModeAvailability": 1      // change to 0
	}
	```

	---

	[**Extensions**](https://chromewebstore.google.com)

	[chrome://extensions/](chrome://extensions/)

	Extensions should be obtained from a trusted source, whether they're hosted on the Chrome Web Store or GitHub. Ensure you trust the developer and consider the lifecycle of the extension as well as where it will be installed, before adding it to your software inventory.

	- [Chromium Security: Extensions FAQ](https://chromium.googlesource.com/chromium/src/+/main/extensions/docs/security_faq.md)
	- Extensions must be granted permission by the user under "Allow access to file URLs"
	- Extensions can only open host applications that have registered a manifest for communicating with the browser, or via downloads.open() which *can* execute untrusted code automatically

	Obtaining extension ID's for administration can be done from the URL of the extension:

	```
	https://chromewebstore.google.com/detail/<extension_name>/<extension_id>
															^^^^^^^^^^^^^^
	```

	Example configuration for extensions, using uBlock Origin.

	- uBlock Origin is the only extension allowed
	- All other extensions are blocked
	- uBlock Origin is automatically installed

	```json
	{
		"ExtensionInstallAllowlist": ["cjpalhdlnbpafiamejdnhcphjbkeiagm"],
		"ExtensionInstallBlocklist": ["*"],
		"ExtensionInstallForcelist": ["cjpalhdlnbpafiamejdnhcphjbkeiagm"]
	}
	```

	---

	**Clipboard**

	- [MDN: Clipboard_API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
	- [web.dev: Clipboard Security and Permissions](https://web.dev/articles/async-clipboard#security_and_permissions)

	Like Firefox, Chrome will prompt the user before a website is able to read the user's clipboard data. However, the active tab can ***write*** to the user's clipboard without requesting permission.

	> As with many new APIs, the Clipboard API is only supported for pages served over HTTPS. To help prevent abuse, clipboard access is only allowed when a page is the active tab. Pages in active tabs can write to the clipboard without requesting permission, but reading from the clipboard always requires permission.

	---

	[**Chrome User-Agent**](https://www.chromium.org/updates/ua-reduction/)

	[chrome://version](chrome://version) will show the current `User-Agent` string.

	You can set a User-Agent string by starting chromium from the CLI with `--user-agent=`:
	```bash
	chromium --user-agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.5005.115 Safari/537.36'
	```

	You can change the User-Agent dynamically (*without installing an extension*) while browsing using the developer tools. Thanks to Micah ([@WebBreacher](https://twitter.com/WebBreacher/status/1572595024046465024)) for sharing this. The linked twitter post shows screenshots of these steps:

	1. Open the developer tools
	2. Navigate to the Network tab
	3. Choose `More network conditions...` (WiFi icon with a small gear on it)
	4. On the new pane that appears, under `User agent` uncheck `Use browser default`
	5. Opening the menu that says `Custom...` will allow you to set your user agent to any modern user agent

	**NOTE**: This change only exists on the tab where you configured it, meaning to maintain the same user agent when opening links in new tabs you must open a blank tab, repeat these steps, and then copy & paste the link into the url bar of the newly configured tab.

	Possible desktop platform values:

	- Windows NT 10.0; Win64; x64
	- Macintosh; Intel Mac OS X 10_15_7
	- X11; Linux x86_64
	- X11; CrOS x86_64 14541.0.0

	Example Values:

	- `Mozilla/5.0 (<platform>; <oscpu>) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/<majorVersion>.<minorVersion>; Safari/537.36`
	- `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.5005.115 Safari/537.36`
	- `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.5005.115 Safari/537.36`

	Edge (Chromium)

	[`edge://version`](edge://version) will show the current `User-Agent` string.

	Captured from Wireshark:
	- `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/102.0.5005.63 Safari/537.36 Edg/102.0.1245.39`

	---

	**[DnsOverHttpsMode](https://chromeenterprise.google/policies/#DnsOverHttpsMode) | [DnsOverHttpsTemplates](https://chromeenterprise.google/policies/?policy=DnsOverHttpsTemplates)**

	- `DnsOverHttpsMode` Accepts `off`, `automatic` (meaning fallback allowed), and `secure` (no fallback allowed)
		- If you're serving DoH via Tailscale *and* using tailscale TLS certificates, `automatic` is required
	- `DnsOverHttpsTemplates` Takes a DoH URL endpoint, see the examples below

	***[Chrome will always use the built-in resolver when you configure DNS-over-HTTPS](https://chromeenterprise.google/policies/#BuiltInDnsClientEnabled), even if you set `BuiltInDnsClientEnabled` to `false`.***

	```json
	{
		// Cloudflare (GET) https://developers.cloudflare.com/1.1.1.1/setup/
		"DnsOverHttpsTemplates": "https://family.cloudflare-dns.com/dns-query",

		// Quad9 (GET) https://dns.quad9.net/dns-query
		"DnsOverHttpsTemplates": "https://dns.quad9.net/dns-query",

		// NextDNS (GET) https://my.nextdns.io/account
		"DnsOverHttpsTemplates": "https://dns.nextdns.io/<profile-id>[/<device-name>]",

		// DNS4EU (GET) https://www.joindns4.eu/for-public#resolver-options
		"DnsOverHttpsTemplates": "https://noads.joindns4.eu/dns-query",

		// Use the {$dns} variable to make a (POST) request
		"DnsOverHttpsTemplates": "https://dns.example.net/dns-query{?dns}"
	}
	```

	---

	**DefaultCookiesSetting | RestoreOnStartup | ClearBrowsingDataOnExitList**

	By default the policy in this repo clears all data when closing the browser. If you want your login sessions and previous tabs to restore, you'll need to change the following:

	- `ClearBrowsingDataOnExitList` != `cookies_and_other_site_data` Removing this line will allow cookies to persist
	- `DefaultCookiesSetting` = `1` Will allow all sites to set cookies, you'll need to delete cookies manually
	- `RestoreOnStartup` = `1` Will restore the last session

	---

	**CookiesAllowedForUrls | URLBlockList | URLAllowList**

	This is an example for Microsoft Teams. When blocking 3rd Party Cookies, SSO and similar technologies will need allow-listed like in this example. Listing URL's in this format will also apply to other allow / blocklist policies as well.

	```json
	{
		"CookiesAllowedForUrls": [
			"https://[*.]microsoft.com",
			"https://[*.]microsoftonline.com",
			"https://[*.]teams.skype.com",
			"https://[*.]teams.microsoft.com",
			"https://[*.]sfbassets.com",
			"https://[*.]skypeforbusiness.com"
		]
	}
	```

	---

	**DefaultSearchProviderSearchURL | DefaultSearchProviderNewTabURL | DefaultSearchProviderName**

	Change them to your preferred default search provider. Examples are given below for DuckDuckGo and Google.

	```
	"DefaultSearchProviderSearchURL": "https://duckduckgo.com/?q={searchTerms}",
	"DefaultSearchProviderSearchURL": "https://www.google.com/search?q={searchTerms}",
	```

	---

	[**DefaultJavaScriptJitSetting**](https://chromeenterprise.google/policies/#DefaultJavaScriptJitSetting)

	- `1` = enabled
	- `2` = disabled

	Example configuration allowing a list of sites to run JavaScript JIT:

	```json
	{
		"DefaultJavaScriptJitSetting": 2,
		"JavaScriptJitAllowedForSites":[
			"https://[*.]youtube.com",
		]
	}
	```

	---

	**[Hardware](https://chromeenterprise.google/policies/#HardwareAccelerationModeEnabled) | [GPU Access](https://chromeenterprise.google/policies/#Disable3DAPIs)**

	```json
	{
		"Disable3DAPIs": true,
		"HardwareAccelerationModeEnabled": false
	}
	```

	---

	**AuthSchemes**

	[Edge v98 security baseline](https://www.microsoft.com/en-us/download/details.aspx?id=55319) uses the following:

	```
	ntlm,negotiate
	```

??? tip ":simple-firefoxbrowser: Firefox"

	> Firefox delivers secure, resilient, and privacy-focused browsing at scale. With enterprise policies in both Firefox or Firefox Extended Support Release (ESR), organizations get flexibility, control, and transparency in a trusted, open-source browser.

	- <https://www.firefox.com/>
	- [Policy Reference](https://firefox-admin-docs.mozilla.org/reference/policies/), [github.com/mozilla/policy-templates](https://github.com/mozilla/policy-templates#preferences)
		- [Preference List](https://firefox-admin-docs.mozilla.org/reference/policies/preferences/) (the `Preferences` policy has numerous sub-keys, available since Firefox 81, Firefox ESR 78.3)
	- [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/)
	- [Blog](https://blog.mozilla.org/en/category/firefox/)
	- [Release Notes](https://www.firefox.com/en-US/firefox/notes/)
	- [OpenSCAP Configuration Guide](https://static.open-scap.org/ssg-guides/ssg-firefox-guide-stig.html)

	Additional References

	- [BlackHillsInfosec: Firefox WebApp Testing Configuration Guide](https://www.blackhillsinfosec.com/towards-quieter-firefox/)
	- [IppSec/parrot-build: Auto-install Extensions and CA's](https://github.com/IppSec/parrot-build/blob/master/roles/customize-browser/templates/policies.json.j2)

	---

	**Install a Policy File**

	In most cases, use `/etc/firefox/policies/policies.json`.

	Directories and file locations for both Firefox and Firefox ESR:

	| OS / Variant | Path | Files |
	|---|---|---|
	| Any (cross-distro, recommended) | `/etc/firefox/` + `/etc/firefox-esr/` | `syspref.js`, `policies/policies.json` |
	| Debian / Ubuntu | `/usr/lib/firefox/` | `firefox.cfg`, `defaults/pref/autoconfig.js`, `distribution/policies.json` |
	| RHEL / Fedora | `/usr/lib64/firefox/` | `firefox.cfg`, `defaults/pref/autoconfig.js`, `distribution/policies.json` |
	| Kali / Debian ESR | `/usr/lib/firefox-esr/` | `firefox.cfg`, `defaults/pref/autoconfig.js`, `distribution/policies.json` |

	**Snap Package**

	Previously the [Firefox Snap package](https://snapcraft.io/firefox) required a `user.js` file to be configured. This was before it could read the policy file at `/etc/firefox/policies/*.json` (there's now an automatic snap connection to provide it read access to this location, however it still cannot read any syspref.js or other .js files in the /etc/firefox* directories).

	If you still need/want to create a `user.js` file, create it within your `~/snap/firefox/common/.mozilla/firefox/<string>.default-release` folder, then to lock the policy file:

	```bash
	sudo chattr +i user.js
	```

	To test that it's locked and cannot be modified:

	```bash
	snap run --shell firefox; rm user.js
	rm: cannot remove 'user.js': Operation not permitted
	```

	**Install a policy file on Kali**

	- Use `/etc/firefox` instead of `/etc/firefox-esr`
	- You only need the policy file, no other configuration files are necessary

	```bash
	sudo rm -rf /etc/firefox-esr/*
	sudo mkdir -p /etc/firefox/policies
	sudo cp ./firefox-policies-kali.json /etc/firefox/policies/policies.json
	```

	---

	**DNS Settings**

	[You can configure DNS-over-HTTPS (DoH) via the policies.json file](https://mozilla.github.io/policy-templates/#dnsoverhttps). Here's an example block:

	```json
	"DNSOverHTTPS": {
		"Enabled": true,
		"ProviderURL": "https://dns.quad9.net/dns-query",
		"Locked": false,
		"ExcludedDomains": [],
		"Fallback": false
	},
	```

	Replace `ProviderURL` with any DoH endpoint. For example:

	- [Cloudflare](https://developers.cloudflare.com/1.1.1.1/setup/): `https://family.cloudflare-dns.com/dns-query`
	- [Quad9](https://dns.quad9.net/dns-query): `https://dns.quad9.net/dns-query`
	- [NextDNS](https://my.nextdns.io/account): `https://dns.nextdns.io/<profile-id>[/<device-name>]` (e.g. `https://dns.nextdns.io/<profile-id>/framework-desktop`)
	- [DNS4EU](https://noads.joindns4.eu/dns-query): `https://noads.joindns4.eu/dns-query`

	---

	**Captive Portals**

	Hardening DNS settings (setting no fallback for DNS over HTTPS) can break captive portal detection. The local network's DNS server wants to hijack your connection and redirect it to the captive portal before you continue.

	You can either allow falling back momentarily, or more simply, you can browse directly to the detection site:

	```bash
	# Check over the CLI for a non-200 response, then visit
	# http://detectportal.firefox.com/canonical.html in your
	# browser.
	wget --server-response -O - http://detectportal.firefox.com/canonical.html
	```

	---

	**WebRTC, Media Extensions, and Conferencing Apps**

	Disabling WebRTC and encrypted media extensions (openh264, widevine) may break functionality on certain web applications. Notably, Zoom, Google Meet, Teams, and likely other conferencing applications work fine with the majority of these hardened settings. However, Discord does not even allow you to make or join calls in some cases. This is being reviewed.

	Troubleshooting:

	| Issue | Related Preferences |
	| --- | --- |
	| Audio / video calls failing to initiate | [`EncryptedMediaExtensions`](https://firefox-admin-docs.mozilla.org/reference/policies/encryptedmediaextensions/) + [`media.peerconnection.enabled`](https://searchfox.org/firefox-main/source/modules/libpref/init/StaticPrefList.yaml#13640), `media.gmp-gmpopenh264.enabled`, `media.gmp-widevinecdm.enabled` |
	| Cannot share other apps on Wayland | [`xdg-desktop-portal`](https://github.com/flatpak/xdg-desktop-portal) failure |
	| Camera / Microphone Blocked | [`Permissions`](https://firefox-admin-docs.mozilla.org/reference/policies/permissions/) |
	| Video or application performance | [`HardwareAcceleration`](https://firefox-admin-docs.mozilla.org/reference/policies/hardwareacceleration/) + [`webgl.disabled`](https://searchfox.org/firefox-main/source/modules/libpref/init/StaticPrefList.yaml#20027) |
	| DRM media playback fails | [`EncryptedMediaExtensions`](https://firefox-admin-docs.mozilla.org/reference/policies/encryptedmediaextensions/) + `media.gmp-widevinecdm.enabled` |

	---

	**Extensions**

	Some important points about extensions: <https://mozilla.github.io/policy-templates/#extensionsettings>

	- `"ExtensionUpdate": false,` only stops the automatic update check, you can still manually update extensions
	- `"installation_mode": "force_installed",` will automatically update those extenisons
	- `"updates_disabled": true,` controls automatic updates for configured extensions, including those `"force_installed"`
	- `"private_browsing": true,` is a relatively new option, allowing extensions to become available in private browsing

	**Useful Extensions**

	These lines can be added to the policies.json file to automatically install the extension(s) listed.

	- [uBlock Origin](https://github.com/gorhill/uBlock)
	- [DuckDuckGo](https://github.com/duckduckgo/duckduckgo-privacy-extension)
	- [Firefox Containers](https://github.com/mozilla/multi-account-containers/#readme)

	```json
		"ExtensionSettings": {
		"*": {
			"blocked_install_message": "Extension blocked by policy",
			"install_sources": ["https://addons.mozilla.org/"],
			"installation_mode": "blocked",
			"allowed_types": ["extension"]
		},
		"uBlock0@raymondhill.net": {
			"installation_mode": "force_installed",
			"install_url": "https://addons.mozilla.org/firefox/downloads/latest/ublock-origin/latest.xpi"
		},
		"jid1-ZAdIEUB7XOzOJw@jetpack": {
			"installation_mode": "force_installed",
			"install_url": "https://addons.mozilla.org/firefox/downloads/latest/duckduckgo-for-firefox/latest.xpi"
		},
		"@testpilot-containers": {
			"installation_mode": "force_installed",
			"install_url": "https://addons.mozilla.org/firefox/downloads/latest/multi-account-containers/latest.xpi"
		}
		},
	```

	[**Firefox Containers**](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/)

	Firefox containers are the equivalent of Chrome profiles, effectively isolating browser sessions. See the [GitHub README](https://github.com/mozilla/multi-account-containers/#readme).

	---

	**Clipboard**

	- [MDN: Clipboard_API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
	- [web.dev: Clipboard Security and Permissions](https://web.dev/articles/async-clipboard#security_and_permissions)

	Both Chrome and Firefox will prompt the user before a website is able to read the user's clipboard data.

	Firefox will also block attempts by a website to automatically set data into the clipboard without user interaction, and notify the user this occurred.

??? info ":fontawesome-brands-edge: Edge"

	The modern version of Edge is Chromium-based, built into Windows.

	- <https://learn.microsoft.com/en-us/microsoft-edge/>
	- [Windows, macOS, Linux channels](https://aka.ms/EdgeEnterprise)
		- [Linux Package Repository](https://learn.microsoft.com/en-us/linux/packages)
	- [Policy Templates](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies)
	- [Extensions Documentation](https://learn.microsoft.com/en-us/microsoft-edge/extensions/landing/)
	- [Release Notes](https://learn.microsoft.com/en-us/microsoft-edge/web-platform/release-notes/)
	- [Security Documentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-security-browse-safer)
	- [OpenSCAP Configuration Guide](https://static.open-scap.org/ssg-guides/ssg-chromium-guide-stig.html)

	---

	*NOTE: the details below for Edge are older notes, and will need reviewed (and most likely updated).*

	**Install Edge**

	Command line instructions adapted from here: <https://www.microsoftedgeinsider.com/en-us/download>

	```bash
	curl -sSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
	sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/
	sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.gpg
	sudo chmod 644 /etc/apt/trusted.gpg.d/microsoft.gpg
	echo "deb [arch=amd64] https://packages.microsoft.com/repos/edge stable main" | sudo tee /etc/apt/sources.list.d/microsoft-edge-stable.list > /dev/null

	sudo apt update
	sudo apt install microsoft-edge-stable
	```

	---

	**Policies to Adjust**

	Restore the previous session when the browser starts:

	```json
	"RestoreOnStartup": 1,
	```

	Maintain login sessions and cookies for specific sites:

	```json
	"SaveCookiesOnExit": [
		"https://[*.]google.com"
	],
	```

	---

	**Policy Notes**

	The following policies will show an `Error` under `Status` but are working and reflected in the settings:

	- BackgroundModeEnabled
	- DefaultBrowserSettingEnabled
	- DiagnosticData
	- TyposquattingCheckerEnabled

??? info ":simple-brave: Brave"

??? info ":simple-safari: Safari"

??? tip ":simple-duckduckgo: DuckDuckGo"

??? example "Ladybird"

	> Ladybird is a truly independent web browser, using a novel engine based on web standards.

	Discovered by following [p0dalirius](https://github.com/p0dalirius?tab=stars), this appears to be focused on *nix and macOS desktop environments for it's first release in 2026 / 2027.

	- <https://github.com/LadybirdBrowser/ladybird>

??? danger ":fontawesome-brands-internet-explorer: IE (Internet Explorer)"

??? info ":material-console-network-outline: lynx"

	> Classic non-graphical (text-mode) web browser. In continuous development since 1992, Lynx sets the standard for text-mode web clients. It is fast and simple to use, with support for browsing via FTP, Gopher, HTTP, HTTPS, NNTP, and the local file system.


## :material-desktop-tower: Operating Systems

??? info ":fontawesome-brands-windows: Windows"

	Each of the ISOs and disk images are openly available to download, both for evaluation and to enter a product key during install for produciton use.

	- [Direct Download Links to ISO's / VHD's](https://techcommunity.microsoft.com/t5/windows-11/accessing-trials-and-kits-for-windows/m-p/3361125)
	- [Windows ISOs (Production Use)](https://www.microsoft.com/en-us/download/windows)
	- [Windows ISOs (Evaluation Use)](https://www.microsoft.com/en-us/evalcenter)
	- [Windows Developer Evaluation VM](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)
	- [Windows 7/8/10 Legacy VM](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)

??? example ":simple-reactos: ReactOS"

	> ReactOS is an Open Source effort to develop a quality operating system that is compatible with applications and drivers written for the Microsoft Windows NT family of operating systems (NT4, 2000, XP, 2003, Vista, 7).
	>
	> The ReactOS project, although currently focused on Windows Server 2003 compatibility, is always keeping an eye toward compatibility with Windows Vista and future Windows NT releases.
	>
	> The code of ReactOS is licensed under GNU GPL 2.0.

	- <https://github.com/reactos/reactos>

??? tip ":simple-apple: iOS"

	Apple's OS powering the iPhone.

	- <https://www.apple.com/os/ios/>
	- <https://www.apple.com/privacy/>
	- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
	- [Apple Security Research](https://security.apple.com/)

	**Lockdown Mode**

	Things can break that Apple may not have intended (because these are not documented and/or are bugs) when you enable lockdown mode:

	- Logging into iCloud via the OS may hang
	- You may not be able to receive the push notification to access iCloud content on the web with enhanced data protection
	- Transferring to a new phone may hang
	- Various iCloud features may stop working, and hang when you try to re-enable them

??? danger ":simple-kalilinux: Kali Linux"

	The most robust pentesting Linux distribution. Includes tools for offense, purple teaming, defense, and forensics.

	- <https://cdimage.kali.org/>
	- <https://www.kali.org/downloads/>
	- <https://www.kali.org/docs/introduction/download-images-securely/>
	- For older images of kali: <https://old.kali.org/>
	- [A New Kali Linux Archive Signing Key](https://www.kali.org/blog/new-kali-archive-signing-key/)

	Obtaining the Kali Linux GPG public key and verifying signatures:

	```bash
	wget -q -O - https://archive.kali.org/archive-key.asc | gpg --import
	gpg --keyserver hkps://keyserver.ubuntu.com --recv-key 827C8569F2518CC677FECA1AED65462EC8D5E4C5
	wget -q https://cdimage.kali.org/current/SHA256SUMS{.gpg,}
	gpg --verify SHA256SUMS.gpg SHA256SUMS
	```

	Current GPG Key File: [0xED65462EC8D5E4C5](https://keyserver.ubuntu.com/pks/lookup?search=827C8569F2518CC677FECA1AED65462EC8D5E4C5&fingerprint=on&op=index)

	```bash
	pub   rsa4096/ED65462EC8D5E4C5 2025-04-17 [SC] [expires: 2028-04-17]
		Key fingerprint = 827C 8569 F251 8CC6 77FE  CA1A ED65 462E C8D5 E4C5
	uid                 [ unknown] Kali Linux Archive Automatic Signing Key (2025) <devel@kali.org>
	```

    (Previous) GPG Key File: [0xED444FF07D8D0BF6](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x44c6513a8e4fb3d30875f758ed444ff07d8d0bf6)

    ```bash
    pub   rsa4096/0xED444FF07D8D0BF6 2012-03-05 [SC] [expires: 2027-02-04]
          Key fingerprint = 44C6 513A 8E4F B3D3 0875  F758 ED44 4FF0 7D8D 0BF6
    uid                             Kali Linux Repository <devel@kali.org>
    sub   rsa4096/0xA8373E18FC0D0DCB 2012-03-05 [E] [expires: 2027-02-04]
    ```

	---

	[**Kali Vagrant Rebuilt: Out With Packer, In With DebOS**](https://www.kali.org/blog/kali-vagrant-rebuilt/)

	This is a good example of using DebOS to replace the steps packer takes to automate building a VM.

	---

	**Validating Pre-built ARM Images**

	You'll notice the [arm-images](https://kali.download/arm-images/current/) do not ship with a detached GPG signature. The best answer to this may be pulling the build scripts yourself so you can review the source, before building your own ARM image. This can take time, so if you prefer to use the pre-built ARM images, you can get a fairly high degree of confidence with the following steps:

	- Ensure you're using DNS over TLS or HTTPS via a trusted provider (e.g. Cloudflare, Google, Quad9)
	- Ensure you're starting from the offical [kali.org](https://www.kali.org/get-kali/#kali-platforms) site, which points you to [kali.download](https://kali.download/)
	- Check the `sha256sum` of the image file, and compare the sha256sums themselves between the SHA256SUM file on [kali.download](https://kali.download/) to what's shown on [kali.org](https://www.kali.org/get-kali/#kali-platforms)
	- **To reduce the likelihood of mitm, use a phone over cellular (basically, another device on another network path) to confirm the SHA256SUM shown on [kali.org](https://www.kali.org/get-kali/#kali-platforms) is the same, this cross-check is the best you can do without GPG signatures**
	- Check the TLS certificate data from both devices, use [crt.sh]()

	If everything aligns, you've done everything you can to validate the image integrity.

	---

	**Customize a Pre-built ARM Image**

	This is just for the pre-built images. This is easier to do if you're building from scratch.

	After imaging the img.xz file onto your USB drive with `dd`, [you can chroot into the filesystem before first boot to make adjustments](https://www.kali.org/docs/arm/raspberry-pi-with-luks-full-disk-encryption-2/#preparing-the-system).

	The steps below assume we've imaged a USB device, either from our host or inside a VM via pass-through, and the device is on the system as `sda`. (VM's typically have `vda`, NVME drives will be named `nvme`)

	```bash
	# Confirm nothing is mounted, if so unmount it
	mount | grep sda

	# Run disk expansion from the host, not inside the chroot, else we can't add anything to
	# the filesystem or modify it (there's no extra room yet)
	sudo parted /dev/sda resizepart 2 100%
	sudo e2fsck -f /dev/sda2
	sudo resize2fs /dev/sda2

	# These commands are from the official Kali docs, linked above, with a few additional notes for Ubuntu
	sudo mkdir -vp /mnt/chroot/
	sudo mount /dev/sda2 /mnt/chroot/
	sudo mount /dev/sda1 /mnt/chroot/boot/
	sudo mount -t proc none /mnt/chroot/proc
	sudo mount -t sysfs none /mnt/chroot/sys
	sudo mount -o bind /dev /mnt/chroot/dev
	sudo mount -o bind /dev/pts /mnt/chroot/dev/pts
	# You'll need the qemu binaries to run the aarch64 Kali installation
	sudo apt install -y qemu-user-static  # qemu-user on Ubuntu 26.04
	sudo cp /usr/bin/qemu-aarch64-static /mnt/chroot/usr/bin/  # qemu-aarch64 on Ubuntu 26.04
	# Chroot mount into Kali
	sudo env LANG=C chroot /mnt/chroot/

	# Confirm freespace
	df -h /

	# Make changes (we land as root)
	apt update;
	adduser --shell /bin/zsh kali # If the user isn't already baked in
	usermod -aG sudo kali  # sudo will allow you to join more groups later
	mkdir /home/kali/.ssh
	touch /home/kali/.ssh/authorized_keys
	chown -R kali:kali /home/kali/.ssh/
	chmod 600 /home/kali/.ssh/*
	# Add authorized_keys, disable password auth over SSH
	echo 'ssh-ed25519 AAAA...' | tee /home/kali/.ssh/authorized_keys >/dev/null
	sed -i 's/^#PasswordAuthentication yes$/PasswordAuthentication no/g' /etc/ssh/sshd_config

	# Unmount
	exit  # exit chroot
	sudo umount /mnt/chroot/dev/pts
	sudo umount /mnt/chroot/dev
	sudo umount /mnt/chroot/sys
	sudo umount /mnt/chroot/proc
	sudo umount /mnt/chroot/boot/
	sudo umount /mnt/chroot

	# If installing over an existing OS running on an NVME HAT, you'll want to
	# ensure boot order is USB > NVME:
	sudo rpi-eeprom-config --edit
	# https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#BOOT_ORDER
	# BOOT_ORDER=0xf164  # Tried in order of right-to-left
	# 4 = USB
	# 6 = NVME
	# 1 = SD
	# You can change this order back to prefer NVME once you install the OS

	# This trick was suggested by ChatGPT 4o, has been tested, and works well.
	# If installing onto an NVME Raspberry Pi HAT you can dd the running OS from
	# the USB drive onto the NVME, then remove the USB and reboot to be running
	# entirely from the NVME HAT.
	sudo dd if=/dev/sda of=/dev/nvme0n1 bs=64K status=progress conv=noerror,sync
	# You'll see a few errors; as long as you can reboot into the NVME, and the
	# system internals show as working, you are set.
	```


??? bug ":simple-ubuntu: REMnux"

	A Linux toolkit for malware analysts. [Lenny Zeltser](https://zeltser.com/) is [one of the maintainers](https://remnux.org/#people).

	- <https://remnux.org/>


??? abstract ":simple-debian: Debian"

	Debian is one of the "main" operating system families of Linux.

	> The Debian Project is an association of individuals, sharing a common goal: We want to create a free operating system, freely available for everyone. Now, when we use the word "free", we're not talking about money, instead, we are referring to software freedom.

	- <https://www.debian.org>
	- <https://www.debian.org/CD/verify>
	- <https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/>
	- For older images of Debian: <https://cdimage.debian.org/mirror/cdimage/archive/>
	- [Package Search](https://www.debian.org/distrib/packages)

	GPG Key:

	```bash
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 'DF9B 9C49 EAA9 2984 3258  9D76 DA87 E80D 6294 BE9B'
	```

	To automate installs, Debian uses `preseed.cfg` files.

	- [debian.org/DebianInstaller/Preseed](https://wiki.debian.org/DebianInstaller/Preseed)
	- [debian.org example-preseed.txt Template](https://www.debian.org/releases/stable/example-preseed.txt)
	- [debian.org/tasksel](https://wiki.debian.org/tasksel)

??? tip ":simple-ubuntu: Ubuntu"

	Ubuntu is a Debian-base Linux distribution developed by Canonical.

	- <https://releases.ubuntu.com> (main images)
	- `https://old-releases.ubuntu.com/releases/$VERSION/` (is how you can version pin URLs to ISOs and signatures, this contians all released images in one page per version)
	- <https://cdimage.ubuntu.com/releases/> (rpi + alternate flavors)
	- <https://cloud-images.ubuntu.com/> (vagrant and cloud provider images)
	- <https://ubuntu.com/download/raspberry-pi>
	- <https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi>
	- [Package Search](https://packages.ubuntu.com/)

    GPG Key File: [0xD94AA3F0EFE21092](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x843938df228d22f7b3742bc0d94aa3f0efe21092)

	```bash
    pub   rsa4096/0xD94AA3F0EFE21092 2012-05-11 [SC]
          Key fingerprint = 8439 38DF 228D 22F7 B374  2BC0 D94A A3F0 EFE2 1092
    uid   Ubuntu CD Image Automatic Signing Key (2012) <cdimage@ubuntu.com>
    ```

	**Ubuntu Pro and ESM (Extended Security Maintenance)**

	[Ubuntu Pro](https://documentation.ubuntu.com/pro/) is free for personal use, and for up to 5 devices. It provides access to [STIG and CIS configuraton automation and auditing](https://documentation.ubuntu.com/security/docs/compliance/), [live-patching the kernel without a need to reboot](https://documentation.ubuntu.com/security/docs/scripts/features/#kernel-livepatches), and [extended security maintenance](https://documentation.ubuntu.com/security/docs/security-updates/esm/) on older distros and packages.

	Something to be aware of is [the ESM repos are pinned with a slightly higher priority; `510`](https://documentation.ubuntu.com/security/docs/security-updates/esm/#repository-pinning). If you're installing a tool from a third-party repo that also exists in the ESM repo, like the GitHub CLI tool (`gh`), you may find the ESM version gets installed by default. You'll need to set a higher priority for these packages if you want to use a third-party apt repo instead.

	**Open Kernel NVIDA Drivers & Wayland**

	- [github.com/NVIDIA/open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules)

	[In 2022 NVIDIA moved to GPL/MIT open-sourced kernel drivers on Linux](https://developer.nvidia.com/blog/nvidia-releases-open-source-gpu-kernel-modules/). This is important to note if you're ever experiencing performance issues with the fully proprietary drivers. For example, one issue recently encountered was moving to Wayland on a host with an NVIDIA GPU. The performance was very rough compared to X11, which led to a few questions.

	NOTE: ChatGPT o3 put together an initial set of suggestions and ideas to resolve performance issues with Wayland on an Ubuntu desktop running an NVIDIA GPU. Something that stood out was trying the open-kernel drivers for NVIDIA. The following references stemmed from this conversation:

	- [NVIDIA Developer Forum Post: Wayland vs X11 Performance](https://forums.developer.nvidia.com/t/wayland-information-for-r555-beta-release/214275)
	- [NVIDIA Linux Driver 560.28.03 Release Details: Prefer Open-kernel by Default](https://www.nvidia.com/en-us/drivers/details/230225/)
	- [Ubuntu 24.10 Release Notes: Wayland is the Default for NVIDIA GPUs](https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878)
		- [Some NVIDIA desktops perform worse in Wayland sessions than Xorg (LP#2081140)](https://bugs.launchpad.net/ubuntu/+source/nvidia-graphics-drivers-560/+bug/2081140)
	- [github.com/NVIDIA/open-gpu-kernel-modules/issues?q=Wayland](https://github.com/NVIDIA/open-gpu-kernel-modules/issues?q=Wayland)

	Ultimately the order of operations for debugging performance issues on NVIDIA desktops seems to be this;

	- Update your system packages, firmware, and Kernel
	- Update your NVIDIA drivers to the latest tested open kernel modules
	- Confirm the performance issues are only present on Wayland and not Xorg
	- Review Ubuntu and NVIDIA driver release notes for any warnings
	- Review the NVIDIA open-gpu-kernel-modules repo for any issues or warnings

??? tip ":simple-popos: Pop!_OS"

	> Pop!_OS is engineered and designed in-house by System76, the US computer manufacturer. From our factory in Colorado, we craft open source software, repairable computers, and airtight firmware-with the aim of empowering users' ambitions on the best-quality product we can muster.

	Pop!_OS is focused on the desktop experience. It's [built on Ubuntu, but functions in a very unique way](https://support.system76.com/articles/difference-between-pop-ubuntu). It's lighter weight, strong GPU support with easy CUDA and TensorFlow install, replacing GRUB with systemd-boot, and creating recovery partitions for reinstalling the OS to name a few.

	- <https://system76.com/pop/>
	- <https://github.com/pop-os>

	GPG Key File: [0x204DD8AEC33A7AFF](https://keyserver.ubuntu.com/pks/lookup?search=63C46DF0140D738961429F4E204DD8AEC33A7AFF&fingerprint=on&op=index)

	```txt
	pub   rsa4096/0x204DD8AEC33A7AFF 2017-06-22 [SC]
		Key fingerprint = 63C4 6DF0 140D 7389 6142  9F4E 204D D8AE C33A 7AFF
	uid                   [ unknown] Pop OS (ISO Signing Key) <info@system76.com>
	sub   rsa4096/0x49F26BFD279696B5 2017-06-22 [E]
	```

	*To obtain the hashes + signature, replace the .iso file in the download URL with the following patterns:*

	```txt
	https://iso.pop-os.org/<version>/amd64/nvidia/<build-num>/SHA256SUMS
	https://iso.pop-os.org/<version>/amd64/nvidia/<build-num>/SHA256SUMS.gpg
	https://iso.pop-os.org/<version>/amd64/intel/<build-num>/SHA256SUMS
	https://iso.pop-os.org/<version>/amd64/intel/<build-num>/SHA256SUMS.gpg
	```


??? tip ":simple-raspberrypi: Raspberry Pi OS"

	> Raspberry Pi needs an operating system to work. This is it. Raspberry Pi OS (previously called Raspbian) is our official supported operating system.

	Many Linux distributions have a version available to run on Raspberry Pi, however there's also Raspberry Pi OS which is built and maintained by the Raspberry Pi Foundation.

	- Verify the .sig file against the img.xz compressed file, not the SHA signatures.
	- <https://www.raspberrypi.org/about/> links to raspberrypi.com
	- <https://www.raspberrypi.com/>
	- <https://www.raspberrypi.com/software/operating-systems/> (links to main images, use the archive link to obtain the .sig)
	- <https://downloads.raspberrypi.com/raspios_arm64/images/> (folder for standard desktop download)
	- <https://github.com/raspberrypi>
	- <https://www.raspberrypi.org/raspberrypi_downloads.gpg.key> GPG key, indexed by search engines, deprecated as of November 24th 2025
	- [Current Raspberry Pi OS and Imager signing key](https://keyserver.ubuntu.com/pks/lookup?search=F4AADD86C4687D69AE04543E796C114AD12B2292&fingerprint=on&op=index)

	```sh
	# Previous Signing Key
	pub   rsa2048/0x8738CD6B956F460C 2017-04-10 [SC] [expires: 2031-04-07]
		Key fingerprint = 54C3 DD61 0D9D 1B4A F82A  3775 8738 CD6B 956F 460C
	uid                   [ unknown] Raspberry Pi Downloads Signing Key
	sub   rsa2048/0x287C051D4228C4CE 2017-04-10 [E] [expires: 2031-04-07]

	# Current Signing Key
	# See: https://www.raspberrypi.com/news/a-new-raspberry-pi-imager/ and https://forums.raspberrypi.com/viewtopic.php?t=394045
	pub   rsa4096/0x796C114AD12B2292 2025-11-24 [SC] [expires: 2027-01-01]
		Key fingerprint = F4AA DD86 C468 7D69 AE04  543E 796C 114A D12B 2292
	uid                   [ unknown] Raspberry Pi Downloads Signing Key
	sub   rsa4096/0x532141F79FA30644 2025-11-24 [E] [expires: 2027-01-01]

	```

	**rpi-imager**

	The Rapsberry Pi Imager is similar to [etcher](https://github.com/balena-io/etcher) or [rufus](https://github.com/pbatard/rufus), in that it allows you to both, write the Raspberry Pi OS to an external device while simultaneously configuring it.

	- <https://downloads.raspberrypi.org/imager/>
	- <https://github.com/raspberrypi/rpi-imager>

	On Linux there's an AppImage binary available if you prefer installing something under a `local/` path instead of using `dpkg`. Regardless, each binary comes with a signature file. You can use the Raspberry Pi public key (above) to verify the file integrity.

	```bash
	# Ensure jq is installed, on Ubuntu / Debian use apt
	sudo apt update; sudo apt install -y jq

	# Obtain the latest signing key
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 'F4AADD86C4687D69AE04543E796C114AD12B2292'

	# Set the version information using GitHub's API to obtain the latest release tag version
	gh_release_info="$(curl -Lf 'https://api.github.com/repos/raspberrypi/rpi-imager/releases/latest')"
	latest_version="$(echo "$gh_release_info" | jq -r '.tag_name' | sed 's/^v//')"

	# Download from https://downloads.raspberrypi.org/imager/
	cd ~/Downloads
	curl -LfO "https://downloads.raspberrypi.org/imager/imager_${latest_version}_amd64.AppImage"
	curl -LfO "https://downloads.raspberrypi.org/imager/imager_${latest_version}_amd64.AppImage.sig"
	# If the download fails, the latest signed version may be one version behind, check this server manually

	# Verify the signature
	gpg --verify imager_${latest_version}_amd64.AppImage.sig imager_${latest_version}_amd64.AppImage

	# Install the AppImage locally without apt or dpkg
	sudo cp ./imager_${latest_version}_amd64.AppImage /usr/local/bin/rpi-imager
	sudo chmod +x /usr/local/bin/rpi-imager
	rpi-imager
	```

??? abstract ":simple-redhat: RHEL (Red Hat Enterprise Linux)"

	> Red Hat Enterprise Linux is an enterprise Linux operating system. It is oriented toward enterprise and commercial users, is certified for many hardware and cloud platforms, and is supported by Red Hat via various subscription options. Compared to Fedora, Red Hat Enterprise Linux emphasizes stability and enterprise-readiness over the latest technologies or rapid releases. More information about Red Hat offerings can be found at [Red Hat's web site](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux).
	>
	> Individual software developers can access a free-of-charge subscription as part of the [Red Hat Developer Program](https://developers.redhat.com/about). Developers can use Red Hat Enterprise Linux on up to 16 physical or virtual systems for development, quality assurance, demos, or small production uses. See the Frequently Asked Questions for the [No-cost Red Hat Enterprise Linux Individual Developer Subscription](https://developers.redhat.com/articles/faqs-no-cost-red-hat-enterprise-linux).

	- <https://www.redhat.com>
	- <https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux>

??? tip ":simple-fedora: Fedora"

	> Fedora is developed by the Fedora Project and sponsored by Red Hat. It follows its own release schedule, with a new version approximately every six months. Fedora provides a modern Linux operating system utilizing many of the latest technologies. It is free for all users and supported via the Fedora community.
	>
	> To create Red Hat Enterprise Linux, some version of Fedora is forked and enters an extensive development, testing and certification process to become a new version of Red Hat Enterprise Linux.

	- <https://getfedora.org>
	- <https://fedoraproject.org/security> (GPG Keys)
	- <https://docs.fedoraproject.org>
	- <https://hub.docker.com/_/fedora>

	To automate installs, Fedora uses [Kickstart files](https://docs.fedoraproject.org/en-US/fedora/f36/install-guide/advanced/Kickstart_Installations/).

??? info ":simple-rockylinux: Rocky"

	> Rocky Linux is an open-source enterprise operating system designed to be 100% bug-for-bug compatible with Red Hat Enterprise Linux. Rocky Linux is under intensive development by the community.

	- <https://rockylinux.org/>
	- <https://docs.rockylinux.org/> (The documentation is very straight forward and easy to understand, if you're learning Fedora or RHEL start here)

	Brief history about Rocky Linux:

	> On December 8, 2020, Red Hat announced that they would discontinue development of CentOS, which has been a production-ready downstream version of Red Hat Enterprise Linux, in favor of a newer upstream development variant of that operating system known as "CentOS Stream". In response, the original founder of CentOS, Gregory Kurtzer, announced via a comment on the CentOS website that he would again start a project to achieve the original goals of CentOS. Its name was chosen as a tribute to early CentOS co-founder Rocky McGaugh. By December 12, the code repository of Rocky Linux had become the top-trending repository on GitHub.

	**Verifying Signatures**

	Interestingly the way to verify the ISO hashes is through this git repo, where the commits of the hashes are signed. This is because Keykeeper (part of the peridot build system) does not sign arbitrary files or artifacts outside of the build system. So rather than having a CHECKSUMS and a detached CHECKSUMS.sig, hashes are commited here by the maintainers.

	- <https://rockylinux.org/resources/gpg-key-info>
	- <https://github.com/rocky-linux/checksums>
	- [GPG Key Fingerprints](https://github.com/rocky-linux/checksums/blob/main/keys/fingerprints)

??? danger ":simple-gentoo: Pentoo"

	- <https://pentoo.ch/>

??? danger ":simple-parrotsecurity: Parrot"

	> Parrot Security (ParrotOS, Parrot) is a Free and Open source GNU/Linux distribution based on Debian Stable designed for security experts, developers and privacy aware people.
	>
	> It includes a full portable arsenal for IT security and digital forensics operations. It also includes everything you need to develop your own programs or protect your privacy while surfing the net.
	>
	> Parrot is available in three main editions, Security, Home and Architect Edition, even as Virtual Machine (Virtual Box, Parallels and VMware), on Raspberry Pi and also on Docker.
	>
	> The operating system ships by default with MATE Desktop Environment, but it is possible to install others DEs.

	- <https://www.parrotsec.org/>

??? tip ":simple-archlinux: Arch Linux"

	- <https://archlinux.org/>
	- <https://archlinux.org/download/>

??? tip ":simple-archlinux: Omarchy"

	> Omarchy is a beautiful, modern & opinionated Linux distribution by DHH.

	Credit to Hippy for sharing this.

	- <https://github.com/omacom/omarchy>
	- <https://omarchy.org/manual/>

	<https://omarchy.org/manual/security/#signing-keys>

	```
	pub   ed25519/0xF0134EE680CAC571 2025-08-28 [SC]
		Key fingerprint = 40DF B630 FF42 BCFF B047  046C F013 4EE6 80CA C571
	uid                   [ unknown] Omarchy <pkgs@omarchy.org>
	sub   cv25519/0xFF4700E516FCE0A8 2025-08-28 [E]
		Key fingerprint = 2839 BEED 54A8 B49A B60B  A862 FF47 00E5 16FC E0A8
	```

??? info ":simple-openbsd: OpenBSD"

	- <https://www.openbsd.org/>
	- <https://www.openbsd.org/faq/faq4.html#Download>

??? info ":simple-freebsd: FreeBSD"

	- <https://www.freebsd.org/where/>
	- <https://docs.freebsd.org/en/articles/pgpkeys/>
	- <https://docs.freebsd.org/pgpkeys/pgpkeys.txt>

??? tip ":simple-pfsense: pfSense"

	pfSense is an excellent choice for both, a home *and* lab router-firewall to begin learning with and protect your real network.

	> The pfSense project is a free network firewall distribution, based on the FreeBSD operating system with a custom kernel and including third party free software packages for additional functionality. pfSense software, with the help of the package system, is able to provide the same functionality or more of common commercial firewalls, without any of the artificial limitations. It has successfully replaced every big name commercial firewall you can imagine in numerous installations around the world, including Check Point, Cisco PIX, Cisco ASA, Juniper, Sonicwall, Netgear, Watchguard, Astaro, and more.

	- <https://www.pfsense.org/download/>
	- <https://github.com/pfsense/>

??? tip ":simple-opnsense: OPNsense"

	OPNsense is a firewall, having [forked from pfSense](https://docs.opnsense.org/history/thefork.html) into it's own distribution.

	- <https://opnsense.org/>
	- <https://docs.opnsense.org/>
	- <https://opnsense.org/download/>

	[**Download and Verification**](https://docs.opnsense.org/manual/install.html#download-and-verification)

	OPNsense uses `openssl` the way that Linux distros use `gpg` to do signature validation.

	- The [downloads page](https://opnsense.org/download/) pulls directly from the [release files directory](https://pkg.opnsense.org/releases/), this has the images, hashes, signatures, and public key
	- Each major version's public key + hashes are also [committed to git](https://github.com/opnsense/changelog/tree/master/community) for secondary verification
	- This is similar to how Rocky Linux "archives" their signatures and hashes

	Note the steps in the documentation linked above verify the hashes and the image separately, versus verifying the hashes to then check the image with those. Detached signatures are available for ***both***, the hashes and uncompressed image files.

	My own example steps, same process but using the signature to verify the hashes:

	```bash
	# Confirm it matches whats on GitHub too
	wget https://pkg.opnsense.org/releases/26.1/OPNsense-26.1.pub

	# Get the hashes + signature
	wget https://pkg.opnsense.org/releases/26.1/OPNsense-26.1.2-checksums-amd64.sha256
	wget https://pkg.opnsense.org/releases/26.1/OPNsense-26.1.2-checksums-amd64.sha256.sig

	# Get the image
	wget https://pkg.opnsense.org/releases/26.1/OPNsense-26.1.2-dvd-amd64.iso.bz2

	# Prepare the public signature (this is the main difference vs gpg)
	openssl base64 -d -in OPNsense-26.1.2-checksums-amd64.sha256.sig -out /tmp/image.sig
	# Verify the sha256sums are valid
	openssl dgst -sha256 -verify OPNsense-26.1.pub -signature /tmp/image.sig OPNsense-26.1.2-checksums-amd64.sha256

	# Confirm the image archive is safe using the verified hashes
	sha256sum -c OPNsense-26.1.2-checksums-amd64.sha256 --ignore-missing

	# Unpack the ISO
	bzip2 -d OPNsense-26.1.2-dvd-amd64.iso.bz2
	```

??? example ":simple-openwrt: OpenWRT"

	Tracking latest stable release notes

	- <https://openwrt.org/releases/start>
	- `https://openwrt.org/releases/<version>/start`
	- `https://openwrt.org/releases/<version>/notes-<version>`

	Downloading latest stable releases

	- <https://downloads.openwrt.org/releases/>
	- <https://openwrt.org/toh/views/toh_fwdownload> (Ctrl+F search device name)
	- <https://openwrt.org/docs/guide-user/security/signatures>

	For UniFi AP AC Lite:

	- `https://downloads.openwrt.org/releases/<version>/targets/<target>/<type>`
	- <https://downloads.openwrt.org/releases/22.03.0/targets/ath79/generic/> (ath79 is the latest target)
		- ubnt_unifiac-lite-squashfs-sysupgrade.bin
		- sha256sums
		- sha256sums.asc

??? tip ":simple-ubiquiti: Ubiquiti"

	- <https://www.ui.com/download/>
	- <https://dl.ui.com/unifi/unifi-repo.gpg>
	- <https://dl.ui.com/unifi/firmware/U7PG2/3.7.58.6385/BZ.qca956x.v3.7.58.6385.170508.0957.bin> (UniFi AP AC Lite firmware v3.7.58)

	Linux package signing key fingerprints:

	```bash
	# Previous
	# https://keyserver.ubuntu.com/pks/lookup?search=4A228B2D358A5094178285BE06E85760C0A52C50&fingerprint=on&op=index
	4A22 8B2D 358A 5094 1782  85BE 06E8 5760 C0A5 2C50

	# Current
	# https://keyserver.ubuntu.com/pks/lookup?search=FCF764DFE6488B0F899E91A17C84148C6904B09E&fingerprint=on&op=index
	pub   rsa4096/0x7C84148C6904B09E 2026-04-01 [SC] [expires: 2036-03-29]
		Key fingerprint = FCF7 64DF E648 8B0F 899E  91A1 7C84 148C 6904 B09E
	uid                             Unifi Network (A key to sign unifi network repositories) <unifi-network@noreply.ui.com>

	```

??? tip ":simple-debian: VyOS"

	> VyOS is a fully open-source Linux-based OS for network devices. It focuses on enterprise, service provider, and network geek audiences.

	It's free to build and use, and nightly prerelease ISO's are available, however they operate on a "pay for prebuilt binaries", plus technical support and custom development services if you'd like to support the project.

	- <https://github.com/vyos/>
	- <https://vyos.net/get/nightly-builds/> (this details verifying the signatures with minisign)
		- <https://github.com/vyos/vyos-nightly-build/blob/main/minisign.pub>
	- <https://github.com/vyos/vyos-nightly-build/releases>
	- [VyOS History](https://docs.vyos.io/en/sagitta/introducing/history.html)

??? info ":simple-truenas: TrueNAS SCALE"

	- <https://github.com/truenas>
	- <https://www.truenas.com/docs/>
	- <https://www.truenas.com/download-truenas-scale/>
	- PGP Key: `C8D6 2DEF 767C 1DB0 DFF4 E6EC 358E AA91 12CF 7946`

??? info ":simple-openmediavault: openmediavault"

	> openmediavault is the next generation network attached storage (NAS) solution based on Debian Linux. It contains services like SSH, (S)FTP, SMB/CIFS, RSync and many more. Thanks to the modular design of the framework it can be enhanced via plugins. openmediavault is primarily designed to be used in home environments or small home offices, but is not limited to those scenarios. It is a simple and easy to use out-of-the-box solution that will allow everyone to install and administrate a Network Attached Storage without deeper knowledge.
	>
	> Note: openmediavault (like other NAS solutions) expects to have full, exclusive control over OS configuration and cannot be used within a container. Also, no graphical desktop user interface can be installed in parallel.

	- <https://github.com/openmediavault/openmediavault>
	- <https://docs.openmediavault.org/en/stable/installation/index.html>


## :material-server-network: Virtualization

??? example "Proxmox"

	Proxmox is a complete open-source platform for virtualization. Built on Debian, it uses a web frontend to manage VM's and containers. You can install and use GUI and headless VM's, as well as manage and work with the underlying OS from a shell. For example it's entirely possible to install an EDR agent onto Proxmox, since it's Debian under the hood.

	- <https://www.proxmox.com/en/>
	- <https://pve.proxmox.com/pve-docs/>

	The ISO URL points to an `/iso/` folder on the Proxmox webiste. Browsing this manually reveals the following files:

	<https://enterprise.proxmox.com/iso/SHA256SUMS.txt>
	<https://enterprise.proxmox.com/iso/SHA256SUMS.asc>

	To verify detached signatures, each major version of Proxmox has the public key available under the `/debian/` folder on the same site:

	<https://enterprise.proxmox.com/debian/>

	You can use these along with the following public key to verify the ISO's integrity:

	=== "Proxmox 8"

		```bash
		gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 'F4E136C67CDCE41AE6DE6FC81140AF8F639E0C39'

		# list keys
		pub   rsa4096/0x1140AF8F639E0C39 2022-11-27 [SC] [expires: 2032-11-24]
			Key fingerprint = F4E1 36C6 7CDC E41A E6DE  6FC8 1140 AF8F 639E 0C39
		uid                   [ unknown] Proxmox Bookworm Release Key <proxmox-release@proxmox.com>
		```

	=== "Proxmox 9"

		```bash
		gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys '24B30F06ECC1836A4E5EFECBA7BCD1420BFE778E'

		# list keys
		pub   rsa4096/0xA7BCD1420BFE778E 2024-11-10 [SCEA] [expires: 2034-11-10]
			Key fingerprint = 24B3 0F06 ECC1 836A 4E5E  FECB A7BC D142 0BFE 778E
		uid                   [ unknown] Proxmox Trixie Release Key <proxmox-release@proxmox.com>
		```

??? example "VMware"

	⚠️ TO DO ⚠️

??? example "VirtualBox"

	VirtualBox is often available in the default Linux repositories, but the **latest supported and patched** version is available directly from VirtualBox's offical repo.

	> VirtualBox is a general-purpose full virtualization software for x86_64 hardware (with version 7.1 additionally for macOS/Arm), targeted at laptop, desktop, server and embedded use.

	It works on Windows, macOS, Linux, and more. You'll also want the VirtualBox Extension Pack if you require USB pass-through or any other advanced features. It's free for personal use and is under a separate license agreement.

	- <https://www.virtualbox.org/>
	- <https://www.virtualbox.org/download/oracle_vbox_2016.asc>

	```txt
	B9F8 D658 297A F3EF C18D  5CDF A2F6 83C5 2980 AECF
	Oracle Corporation (VirtualBox archive signing key) <info@virtualbox.org>
	```

??? example "QEMU"

	QEMU is available through your Linux distro's default package repos, and macOS's Homebrew / MacPorts. This is the recommended way to install it.

	QEMU could be thought of as the Hyper-V of Linux. It benefits from the KVM acceleration on Linux making the performance incredible, and in some sense is the most ubiquitously supported hypervisor across the distros, likely because of the KVM integration. You'll see this on Ubuntu where `apt` now checks to see if QEMU VM's are running.

	This is just my opinion and experience after moving to Hyper-V and QEMU from VMWare and VirtualBox. QEMU is also being used by Proxmox, which is another benefit to building and understanding QEMU images if you're using QEMU for desktop use cases and Proxmox as a virtualization server.

	- <https://www.qemu.org/download/>
	- <https://www.qemu.org/documentation/>
	- <https://gitlab.com/qemu-project/qemu>

??? example "oVirt"

	> oVirt is an open-source distributed virtualization solution, designed to manage your entire enterprise infrastructure. oVirt uses the trusted KVM hypervisor and is built upon several other community projects, including libvirt, PatternFly, and Ansible.
	>
	> - Rich web-based user interfaces for both admin and non-admin users
	> - Integrated management of hosts, storage, and network configuration
	> - Live migration of virtual machines and disks between hosts and storage
	> - High availability of virtual machines in the event of host failure

	- <https://www.ovirt.org/>
	- <https://github.com/oVirt>

??? example "Waydroid"

	A container-based approach to boot a full Android system on regular GNU/Linux systems running Wayland based desktop environments.

	Discovered via [pasadoorian/waydroid-mitm-lab](https://github.com/pasadoorian/waydroid-mitm-lab).

	- <https://waydro.id/>
	- <https://docs.waydro.id/>
	- <https://github.com/waydroid/waydroid>

## :octicons-beaker-16: Labs & Simulations

??? danger "Atomic Red Team"

	[Invoke-AtomicReadTeam](https://github.com/redcanaryco/invoke-atomicredteam) is an execution framework in PowerShell to run [Atomic Tests](https://github.com/redcanaryco/atomic-red-team/wiki/Getting-Started#choose-a-test), which are adversary emulation tests mapped to MITRE ATT&CK.

	- <https://github.com/redcanaryco/atomic-red-team>

??? danger "PANIX (Persistence Against *NIX)"

	> Customizable Linux Persistence Tool for Security Research and Detection Engineering.

	- <https://github.com/Aegrah/PANIX>
	- [Linux Detection Engineering - A Primer on Persistence Mechanisms](https://www.elastic.co/security-labs/primer-on-persistence-mechanisms)
	- [Linux Detection Engineering - A Sequel on Persistence Mechanisms](https://www.elastic.co/security-labs/sequel-on-persistence-mechanisms)
	- [Linux Detection Engineering - A Continuation on Persistence Mechanisms](https://www.elastic.co/security-labs/continuation-on-persistence-mechanisms)
	- [Linux Detection Engineering - Approaching the Summit on Persistence Mechanisms](https://www.elastic.co/security-labs/approaching-the-summit-on-persistence)
	- [Linux Detection Engineering - The Grand Finale on Linux Persistence](https://www.elastic.co/security-labs/the-grand-finale-on-linux-persistence)

??? example "GOAD (Game of Active Directory)"

	> The purpose of this tool is to give pentesters a vulnerable Active directory environment ready to use to practice usual attack techniques. The idea behind this project is to give you an environment where you can try and train your pentest skills without having the pain to build all by yourself. This repository was build for pentest practice.

	Effectively, this can spin up really fast (as quick as a couple hours) on a Kali Linux host running VirtualBox as the Hypervisor. There's also a Proxmox option, but for this you may want to look at Ludus below.

	It goes without saying you need a fair amount of resources to run this, and it will be extremely expensive in the cloud.

	- <https://github.com/Orange-Cyberdefense/GOAD>
	- <https://orange-cyberdefense.github.io/GOAD/>

??? example "Ludus"

	This was initially discovered on [Paul's Security Weekly #861](https://securityweekly.com/psw-861). It appears to be built on top of Proxmox *and* Game of AD, with a number of other options and features for a completely automated home lab experience.

	> Ludus is a system to build easy-to-use cyber environments, or "ranges" for testing and development.
	>
	> Built on Proxmox, Ludus enables advanced automation while still allowing easy manual modifications or setup of virtual machines and networks.

	- <https://gitlab.com/badsectorlabs/ludus>

??? example "Nuclei-Templates-Labs"

	> A comprehensive collection of vulnerable environments paired with ready-to-use Nuclei templates for practical security testing and learning!

	- <https://github.com/projectdiscovery/nuclei-templates-labs>

??? example "SamuraiWTF (Web Training Framework)"

	This version of the project is expirimental only for now.

	- <https://github.com/secureideas/samuraiwtf>

??? example "VulnServer"

	An intentionally vulnerable listening process, meant to demonstrate buffer overflows.

	This project is referenced in many buffer overflow practice courses. The source code is short enough to read over in a few minutes and can be compiled fairly easily, meaning you can make changes and attempt to patch the code to remove the vulnerability too.

	- <https://github.com/stephenbradshaw/vulnserver>

??? example "OWASP Juice Shop"

	> OWASP Juice Shop is probably the most modern and sophisticated insecure web application! It can be used in security trainings, awareness demos, CTFs and as a guinea pig for security tools! Juice Shop encompasses vulnerabilities from the entire OWASP Top Ten along with many other security flaws found in real-world applications!

	- <https://github.com/juice-shop>
	- <https://github.com/bkimminich/juice-shop#docker-container>
	- <https://github.com/juice-shop/pwning-juice-shop>

??? example "VulHub"

	Dockerized Vulnerable Software. These should be run in an isolated environment, such as a VM you would use for malware analysis.

	- <https://github.com/vulhub/vulhub>

??? example "Snyk Goof"

	> A vulnerable Node.js demo application.

	- <https://github.com/snyk-labs/nodejs-goof>


## :fontawesome-solid-gear: Hardware

??? example "geerlingguy/mini-rack"

	> Miniature rack builds, for portable or compact Homelabs.

	- <https://github.com/geerlingguy/mini-rack>


??? example "Framework Desktop (AMD Ryzen AI Max)"

	[frame.work/desktop](https://frame.work/desktop?tab=specs)

	This appears to be a relatively affordable and compact option for gaming, self-hosted AI workloads, and more. The raw compute power and size makes it a good candidate for a homelab server.

	Proxmox is not officially supported, but there are early reports of PVE 9.0+ working with the 6.17 kernel. Framework suggests kernel 6.15 or newer. This needs to be tested.

	- [frame.work: Official Distro Support](https://frame.work/desktop?tab=linux)
	- [Proxmox Forum: AMD Ryzen AI Max+ 395 / Radeon 8060S Support](https://forum.proxmox.com/threads/amd-ryzen-ai-max-395-radeon-8060s-support.168225/)

??? tip "System76"

	> Powerful Linux Computers

	- <https://system76.com/>

	Laptops, desktops, workstations, mini computers, servers, and keyboards. System76 is also the developer / maintainer of [`pop!_os`](https://system76.com/pop/).

??? tip "Raspberry Pi"

	[**Secure Boot Chain of Trust**](https://github.com/raspberrypi/usbboot/tree/master/docs)

	- [Raspberry Pi4 Boot Process](https://github.com/raspberrypi/usbboot/blob/master/docs/secure-boot-chain-of-trust-2711.pdf)
	- [Raspberry Pi5 Boot Security](https://github.com/raspberrypi/usbboot/blob/master/docs/secure-boot-chain-of-trust-2712.pdf)
	- [Raspberry Pi boot EEPROM](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#raspberry-pi-boot-eeprom)
	- [EEPROM boot flow](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#eeprom-boot-flow)
	- [BCM Chip Overviews and Datasheets](https://www.raspberrypi.com/documentation/computers/processors.html#bcm2711)
	- [OTP register and bit definitions](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#otp-register-and-bit-definitions)
	- [github.com/raspberrypi/firmware/issues/1857 Support loading custom ARM firmware from EEPROM](https://github.com/raspberrypi/firmware/issues/1857)

	The first two references above detail the entire boot process for the most recent Raspberry Pi hardware models (4 and 5 at the time of writing this note). Separately from how Secure Boot works here, these documents help answer questions regarding the level of persistence an adversary could potentially reach on a Raspberry Pi, if for example a device is compromised.

	In the case of the Pi5, "the BOOTROM *always* verifies the RPi signature and RPi `fw_min_ver` which is defined by the RPi per ROM key". It's also evident from the open issue ([#1857](https://github.com/raspberrypi/firmware/issues/1857)) that loading custom firmware from the EEPROM isn't possible *yet*. Couple that with the BOOTROM and OTP registers containing some factory-programmed data that's not writable, suggests that only properly signed firmware updates can be applied.

	Data sheets or supporting documentation that speaks to this more directly will be quoted or added here over time.

??? tip "Pineapple Pager"

	- [notes/pineapple-pager](./notes/pineapple-pager.md)


## :material-network: Networking

??? tip "netmiko"

    - [ktbyers/netmiko](https://github.com/ktbyers/netmiko)

??? example "napalm"

    - [napalm-automation/napalm](https://github.com/napalm-automation/napalm)
    - [napalm-automation/napalm-ansible](https://github.com/napalm-automation/napalm-ansible)


## :fontawesome-solid-code: DevOps

!!! abstract "Open Source Licensing"

	If you need to choose a license, or learn more about one, these are the best resources to start with:

	- [choosealicense.com](https://choosealicense.com/appendix/) (created by GitHub)
	- [GitHub Docs: Licensing a Repo](https://docs.github.com/articles/licensing-a-repository)
	- [Open Source Guide: Choosing a License](https://opensource.guide/legal/#which-open-source-license-is-appropriate-for-my-project) (recommended by GitHub)
	- [SPDX License ID List](https://spdx.org/licenses/) (found via [licensee](https://github.com/licensee/licensee))
	- [Open Community and Resource Hub for Open Source Managers and OSPO Practitioners](https://github.com/todogroup) (found via [licensee](https://github.com/licensee/licensee))

	**licensee**

	GitHub uses [licensee](https://github.com/licensee/licensee) to detect a repo license. [This page](https://github.com/licensee/licensee/blob/master/docs/what-we-look-at.md) details what licensee looks at to determine the repo license.

	**SPDX License Identifiers**

	The [SPDX license guidance](https://spdx.dev/learn/handling-license-info/) is the easiest way to note what license(s) each file falls under in your project.

	> In each file in your project, just add a single line in the following format, tailored to your license(s) and the comment style for that file's language:
	>
	> - `// SPDX-License-Identifier: MIT`
	> - `/* SPDX-License-Identifier: MIT OR Apache-2.0 */`
	> - `# SPDX-License-Identifier: GPL-2.0-or-later`

??? example "shields.io Badges"

	> Shields.io is a service for concise, consistent, and legible badges, which can easily be included in GitHub readmes or any other web page. The service supports dozens of continuous integration services, package registries, distributions, app stores, social networks, code coverage services, and code analysis services. It is used by some of the world's most popular open-source projects.

	- <https://shields.io/>
	- <https://github.com/badges/shields>

??? example "debos"

	> debos is a tool to make the creation of various Debian-based OS images simpler. While most other tools focus on specific use-cases, debos is designed to be a toolchain making common actions trivial while providing enough rope to do whatever tweaking which might be required behind the scenes.
	>
	> debos expects a YAML file as input and runs the actions listed in the file sequentially. These actions should be self-contained and independent of each other.

	Discovered in the [Kali Linux build-scripts repo for kali-vm](https://gitlab.com/kalilinux/build-scripts/kali-vm/-/tree/main?ref_type=heads#kali-vm-image-builder).

	- <https://github.com/go-debos/debos>

??? example "pulumi"

	> Pulumi Infrastructure as Code is the easiest way to build and deploy infrastructure, of any architecture and on any cloud, using programming languages that you already know and love. Code and ship infrastructure faster with your favorite languages and tools, and embed IaC anywhere with Automation API.
	>
	> Simply write code in your favorite language and Pulumi automatically provisions and manages your resources on AWS, Azure, Google Cloud Platform, Kubernetes, and 120+ providers using an infrastructure-as-code approach. Skip the YAML, and use standard language features like loops, functions, classes, and package management that you already know and love.

	Suggested by [yroc92](https://github.com/yroc92) for infrastructure-as-code workflows.

	- <https://github.com/pulumi/pulumi>
	- <https://www.pulumi.com/docs/>

??? example "Answer Files (Unattend.xml)"

	> Answer files (or Unattend files) can be used to modify Windows settings in your images during Setup. You can also create settings that trigger scripts in your images that run after the first user creates their account and picks their default language.
	>
	> Windows Setup will automatically search for answer files in certain locations, or you can specify an unattend file to use by using the `/unattend:<file.xml>` option when running Windows Setup (setup.exe).

	- [Microsoft: Automate Windows Setup](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/automate-windows-setup?view=windows-11)

	This is a series of useful resources for automated or unattended Windows provisioning.

	- <https://github.com/StefanScherer/packer-windows>
	- <https://github.com/rgl/windows-vagrant>
	- <https://schneegans.de/windows/unattend-generator/>
	- <https://github.com/cschneegans/unattend-generator/>
	- [Microsoft: Create your own Answer file](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/update-windows-settings-and-scripts-create-your-own-answer-file-sxs?view=windows-11)
	- [Microsoft: Unattended Windows Setup Reference](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/)
	- [Microsoft: Answer File Search Order](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-setup-automation-overview?view=windows-11#implicit-answer-file-search-order)
	- [Microsoft: setup.exe /unattend](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-setup-command-line-options?view=windows-11#unatten)
	- [Microsoft: Disk Configuration XML](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-setup-diskconfiguration-disk-modifypartitions-modifypartition-typeid#xml-example)
		- [Microsoft: How to Configure UEFI/GPT-based Disks (Manually)](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh824839(v=win.10))
		- [Microsoft: How to Configure UEFI/GPT-based Disks (Autounattend.xml)](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh825702(v=win.10))
		- [Microsoft: How to Configure BIOS/MBR-based Disks](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-8.1-and-8/hh825146(v=win.10))

??? example "Windows unattend.xml Generator"

	This is both a .NET library and website that can be used to generate customized `unattend.xml` files to provision Windows machines. Playing around with the settings is a great way to see how these files can be built, especially if you compare them to the files found in [StefanScherer/packer-windows](https://github.com/StefanScherer/packer-windows).

	Suggested by [rpinz](https://github.com/rpinz) as a way to pick up Windows automation faster.

	- <https://github.com/cschneegans/unattend-generator>
	- <https://schneegans.de/windows/unattend-generator/>


### :material-magnify-scan: Securing GitOps

!!! example "Code Review, Secrets Scanning, & Threat Hunting"

	The question (now particularly with AI agents reviewing potentially untrusted code) is how can we quickly review and analyze source code? Beyond developing and [enforcing a `managed-settings.json`](https://github.com/straysheep-dev/agent-configs) or your tool's equivalent for your agents to operate under, to limit the blast radius should they become compromised via prompt injection (which there's no good way to really stop), there needs to be a way to parse a lot of code and git history at once.

	Two tools that will help you here are [titus](https://github.com/praetorian-inc/titus) and [brutus](https://github.com/praetorian-inc/brutus).

???	question "titus"

	[Titus](https://github.com/praetorian-inc/titus) is a secrets scanner. What makes this the go-to tool is its speed, and ability to read custom rule files. Treat reviewing (untrusted) code like a threat hunt. Use patterns from malware analysis tools such as [bstrings](https://github.com/EricZimmerman/bstrings) to identify interesting files, function calls, and more before you ever have an AI ingest untrusted code. There's also no reason why you couldn't use this for threat hunting in general, similar to yara.

	Scan a directory recursively, optionally git history if it's a git repo.

	```bash
	titus scan /path/to/code --rules ./custom_rules.yaml [--git]
	```

	Use with `strings` or `floss` to scan general binary files that titus cannot read:

	```bash
	# strings
	strings -n 10 /path/to/sample | tee /tmp/strings.out >/dev/null; titus scan /tmp/strings.out --rules ./custom_rules.yaml

	# floss
	floss -n 10 --only static -- /path/to/sample | tee /tmp/strings.out >/dev/null; titus scan /tmp/strings.out --rules ./custom_rules.yaml
	```

	Titus also creates a report under `./titus.db` that you can access and browse interactively in a CLI-UI.

	```bash
	titus explore
	```

	Here the results are organized by rule matched, colors highlight what you're looking at, and you can scroll through each hit one at a time very quickly.

	**Cyclic Workflow**

	Titus alone is very powerful, but it does not fully replace something like YARA. YARA also cannot fully replace FLOSS. What this means is, it's worth highlighting titus' limitations when it comes to binary files; YARA's strength is the ability to parse binary exectuables. YARA also cannot full decode data the way FLOSS does. Using all three tools together in a cycle will lead to a more complete analysis. FLOSS can deobfuscate strings, then both YARA and titus can parse through those results + any binary data.

??? danger "brutus"

	[Brutus](https://github.com/praetorian-inc/brutus) is somewhat similar to crackmapexec / netexec, which pentesters will be familiar with. It's built for use in a pipeline, meaning imagine the credentials you discovered with titus + existing lists of known bad credentials can be audited for at scale, as part of the DevOps process.

	The example the project's README provides illustrates this. Note that it supports Nerva, naabu, nmap, and masscan.

	> ```bash
	> # Full network credential audit in one pipeline (JSON mode)
	> naabu -host 10.0.0.0/24 -p 22,3306,5432,6379 -silent | nerva --json | brutus creds --json
    >
	> # Or use Nerva's default URI output — no --json flags needed
	> naabu -host 10.0.0.0/24 -p 22,3306,5432,6379 -silent | nerva | brutus creds`
	> ```

	Just like titus [pre-built binaries are available](https://github.com/praetorian-inc/brutus#installation).

??? danger "Securing VSCode"

	[**VSCode Restricted Mode**](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)

	To define exactly what extensions can be installed and set restricted mode globally in `settings.json`:

	```json
	{
		"extensions.allowed": {},
		"security.workspace.trust.emptyWindow": false
	}
	```

	> Restricted Mode tries to prevent automatic code execution by disabling or limiting the operation of several VS Code features: tasks, debugging, workspace settings, and extensions.
	>
	> To see the full list of features disabled in Restricted Mode, you can open the Workspace Trust editor via the Manage link in the banner, or by selecting the Restricted Mode badge in the Status Bar.
	>
	> **Important**: Workspace Trust can't prevent a malicious extension from executing code and ignoring Restricted Mode. You should only install and run extensions that come from a well-known publisher that you trust.

	Tasks are defined in the workspace `.vscode` folder. This folder **is** cloned when git cloning a remote project.

	[**VSCode AI Integrations**](https://code.visualstudio.com/docs/supporting/FAQ#_can-i-disable-ai-functionality-in-vs-code)

	This section focuses only on AI features built-in to VSCode itself. It does not account for AI that may be a part of extensions, or those that were deployed on the machine outside or alongside VSCode. Some things to consider include where and how you've deployed VSCode, the local as well as remote data the VSCode process can potentially access, and the licensing + data protections of your account(s).

	The [GitHub Copilot Trust Center FAQ](https://copilot.github.trust.page/faq#commercial) covers a number of these questions, including use of third-party models like Claude or Gemini in VSCode.

	To disable or allow the built-in AI features:

	```json
	{
		"chat.disableAIFeatures": true
	}
	```

	According to the [documentation](https://code.visualstudio.com/docs/supporting/FAQ#_can-i-disable-ai-functionality-in-vs-code):

	> This disables and hides features like chat or inline suggestions in VS Code and disables the Copilot extensions.
	>
	> If you have previously disabled the built-in AI features, your choice is respected upon updating to a new version of VS Code.
	>
	> ...If you disable AI functionality in VS Code or if you don't login to your Copilot subscription from VS Code, your data is not sent to the Copilot backend services.

	[**Git Hooks**](https://git-scm.com/docs/githooks) and [**Customizing Git Hooks**](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)

	Git hooks are scripts stored under `$GIT_DIR/hooks/*` or `git config core.hooksPath/*` in a project. The default/bundled example scripts all end with `.sample` and won't execute without a proper file extension. Git hooks can execute bash, Perl, Python, or really any scripting language.

	**Git hooks do not get cloned when you clone or otherwise fetch the upstream source of a project. You will need to add these yourself similar to local git config settings.**


#### :octicons-codescan-16: Code Review

!!! abstract "OWASP - Source Code Analysis Tools"

	The OWASP Foundation has a page dedicated to summarizing the strengths / weaknesses, and a list of source code analysis tools.

	- <https://owasp.org/www-community/Source_Code_Analysis_Tools>

??? example "semgrep"

	> Semgrep is a fast, open-source, static analysis tool that searches code, finds bugs, and enforces secure guardrails and coding standards. Semgrep supports 30+ languages and can run in an IDE, as a pre-commit check, and as part of CI/CD workflows.

	- <https://github.com/semgrep/semgrep>

	The benefit of semgrep over other static analysis tools is it's lightweight, requiring only a [pip install](https://github.com/semgrep/semgrep#option-2-getting-started-from-the-cli).

??? example "joern - The Bug Hunter's Workbench"

	> Joern is a platform for analyzing source code, bytecode, and binary executables. It generates code property graphs (CPGs), a graph representation of code for cross-language code analysis. Code property graphs are stored in a custom graph database. This allows code to be mined using search queries formulated in a Scala-based domain-specific query language. Joern is developed with the goal of providing a useful tool for vulnerability discovery and research in static program analysis.

	- <https://github.com/joernio/joern>

??? example "osv-scanner"

	> Use OSV-Scanner to find existing vulnerabilities affecting your project's dependencies. OSV-Scanner provides an officially supported frontend to the OSV database and CLI interface to OSV-Scalibr that connects a project's list of dependencies with the vulnerabilities that affect them.
	>
	> OSV-Scanner supports a wide range of project types, package managers and features, including but not limited to:
	>
	> - Languages: C/C++, Dart, Elixir, Go, Java, Javascript, PHP, Python, R, Ruby, Rust.
	> - Package Managers: npm, pip, yarn, maven, go modules, cargo, gem, composer, nuget and others.
	> - Operating Systems: Detects vulnerabilities in OS packages on Linux systems.
	> - Containers: Scans container images for vulnerabilities in their base images and included packages.
	> - Guided Remediation: Provides recommendations for package version upgrades based on criteria such as dependency depth, minimum severity, fix strategy, and return on investment.

	- <https://github.com/google/osv-scanner>

	This tool also assists in identifying supply-chain issues.

	osv-scanner supports call analysis, but note that [rust call analysis executes `build.rs` files that can result in RCE](https://google.github.io/osv-scanner/usage/scan-source#scanning-with-call-analysis).

??? question "graphviz"

	> Graphviz is maintained by volunteers. Most work is aimed at improving the overall quality of the code (readability, consistency, organization, and portability), modernizing the build toolchain, and supporting the external audience and ecosystem for graphviz. This effort is supported by an extensive regression test suite. Occasionally, work can address new features, running time bottlenecks or specific bugs.

	- <https://gitlab.com/graphviz/graphviz>

??? example "code2flow"

	> Code2flow generates call graphs for dynamic programming language. Code2flow supports Python, JavaScript, Ruby, and PHP.

	- <https://github.com/scottrogowski/code2flow>

??? example "PyCQA/bandit"

	> Bandit is a tool designed to find common security issues in Python code. To do this Bandit processes each file, builds an AST from it, and runs appropriate plugins against the AST nodes. Once Bandit has finished scanning all the files it generates a report.

	- <https://github.com/PyCQA/bandit>

??? example "datadog/guarddog"

	> GuardDog is a CLI tool that identifies malicious PyPI and npm packages, Go modules, Rust crates, RubyGems, GitHub actions, or VSCode extensions. It runs static analysis on package source code (through YARA rules) and analyzes package metadata to detect supply chain attacks.
	>
	> What makes GuardDog different: Instead of just listing suspicious patterns, GuardDog correlates findings to identify actual risks based on attack chains. A package needs both the capability to perform an action (e.g., network access) and a threat indicator (e.g., suspicious domain) in the same file to be flagged as high risk.

	- <https://github.com/datadog/guarddog>


### :material-link: Supply Chain


#### :simple-gnuprivacyguard: GPG

!!! abstract "Verifying GPG Signatures"

	This is documented best, in my opinion, by the Kali Linux team (though, basically every Linux-based distro has these exact instructions if you look). It explains how it works (the web of trust vs the root of trust) and the risks of not checking signatures.

	- [Kali Linux Docs: Verifying Images](https://www.kali.org/docs/introduction/download-official-kali-linux-images/#verifying-your-downloaded-kali-image)
	- [Kali Linux Docs: Download Images Securely](https://www.kali.org/docs/introduction/download-images-securely/)

	Once you understand how GPG works, you realize if you know a key fingerprint, you should cross reference it:

	- From a different device, on a different network, still over TLS
	- Checking historical keyserver data, git history, wayback machine data
	- Making **your own note of this fingerprint**, from here on this is how this works

	In theory, everyone has a keyring, and you add a known key to your keyring. This has advantages and disadvantages. For CI/CD and DevOps workflows, my own use involves determining the legitimacy of a key fingerprint, and pinning that fingerprint or subsequent checksums that key can verify, into Packer templates or Ansible roles. This is just one example, of how you don't need a keyring everywhere, you just need to verify the data and keep track of it somehow. Another example is Rocky Linux. Rocky's checksums are published using git, and the commits are signed by known developer keys, which is unique from most other distros.


#### :material-key-link: cosign

!!! abstract "What is cosign?"

	Cosign is a new and modern mechanism for signing + verifying containers and binary artifacts.

	> Cosign supports:
    >
    > - "Keyless signing" with the Sigstore public good Fulcio certificate authority and Rekor transparency log (default)
    > - Hardware and KMS signing
    > - Signing with a cosign generated encrypted private/public keypair
    > - Container Signing, Verification and Storage in an OCI registry.
    > - Bring-your-own PKI

	- <https://github.com/sigstore/cosign>
	- <https://www.sigstore.dev/how-it-works>
	- <https://docs.sigstore.dev/about/overview/>

??? tip "Verifying Release Artifacts with Cosign"

	*These steps were followed and tested on [caddy](https://caddyserver.com/docs/signature-verification), with the addition of including the cert identity and issuer args after seeing the CLI output and researching what it meant. This is just one of many combinations of signature files and how to verify them.*

	[Install cosign](https://docs.sigstore.dev/cosign/system_config/installation/), `go` is the easiest method here.

	```bash
	go install github.com/sigstore/cosign/v3/cmd/cosign@latest
	```

	Download the artifact + signature files.

	```bash
	# The checksums txt, pem, and sig files
	curl -LO https://github.com/<org>/<repo>/releases/download/<tag>/<checksums-file>.txt
	curl -LO https://github.com/<org>/<repo>/releases/download/<tag>/<checksums-file>.pem
	curl -LO https://github.com/<org>/<repo>/releases/download/<tag>/<checksums-file>.sig

	# Artifact you're verifying
	curl -LO https://github.com/<org>/<repo>/releases/download/<tag>/<artifact-file>
	```

	Decode the cert and pull the identity + issuer, this is only necessary for you to read the cert file and determine the arguments for `--certificate-oidc-issuer` and `--certificate-identity`, which seem to be the first items in the SAN field of the cert.

	```bash
	base64 -d < <checksums-file>.pem > cert.pem
	openssl x509 -in cert.pem -text
	```

	This gives you:

	- `X509v3 Subject Alternative Name`, which has the workflow URI
	- OID `1.3.6.1.4.1.57264.1.1`, which contains the OIDC issuer

	[Each OID in the SAN field has a specific meaning](https://github.com/sigstore/fulcio/blob/main/docs/oid-info.md). Just know the first one is the OIDC issuer.

	[Verify the signature](https://docs.sigstore.dev/cosign/verifying/verify/).

	```bash
	COSIGN_EXPERIMENTAL=1 ~/go/bin/cosign verify-blob \
		--certificate <checksums-file>.pem \
		--signature <checksums-file>.sig \
		--certificate-identity "<URI value from the SAN>" \
		--certificate-oidc-issuer "<OID 1.1 value from the SAN>" \
		<checksums-file>.txt
	```

	*`cosign` accepts the raw (still base64) `.pem` here. No need to reuse the decoded `cert.pem`.*

	You're looking for `Verified OK`.

	Verify the binary against the now-trusted checksums.

	```bash
	sha256sum -c <checksums-file>.txt --ignore-missing
	```


#### :octicons-terminal-16: gh

??? tip "Verifying Release Artifacts with gh"

	*Assisted-by: Claude:claude-sonnet-5-5*

	`gh attestation verify` checks a downloaded release asset against its GitHub artifact attestation (Sigstore-signed build provenance). A passing check means the asset was built by a workflow in the repo you expect, not just that the download matches a checksum published next to it. The steps below fetch everything first, then verify from local files, which makes it easy to script.

	*The example uses [uv](https://github.com/astral-sh/uv) release assets. Swap in your own repo, tag, and asset name.*

	```bash
	repo=astral-sh/uv; tag=0.13.8; asset=uv-x86_64-unknown-linux-gnu.tar.gz
	api="https://api.github.com/repos/$repo"
	work=$(mktemp -d); cd "$work"

	# The asset's sha256 digest comes from the release metadata
	digest=$(curl -fsS "$api/releases/tags/$tag" |
		jq -r --arg n "$asset" '.assets[] | select(.name == $n) | .digest')
	[ -n "$digest" ] && [ "$digest" != null ] || { echo "no digest for $asset" >&2; exit 1; }

	# The asset itself, and its attestation bundle(s)
	curl -fsSLO "https://github.com/$repo/releases/download/$tag/$asset"
	curl -fsS "$api/attestations/$digest" | jq -c '.attestations[].bundle' > "$asset.jsonl"

	# Sigstore trusted root
	gh attestation trusted-root > trusted_root.jsonl

	# Verify
	gh attestation verify "./$asset" \
		--bundle "$asset.jsonl" \
		--custom-trusted-root trusted_root.jsonl \
		--repo "$repo"
	```

	Things worth knowing about this flow:

	- The digest is only a lookup key for finding the attestation. The trust comes from `gh` validating the bundle's signature against the trusted root, and from `--repo` pinning which repository must have produced the asset.
	- The API calls above are unauthenticated, so they are rate limited.
	- Because `--bundle` and `--custom-trusted-root` are passed, the verify step uses only local files.
	- You're looking for `Verification succeeded!`. Any other result means verification failed.

	- <https://github.com/cli/cli>
	- <https://cli.github.com/manual/gh_attestation_verify>
	- <https://docs.github.com/en/actions/concepts/security/artifact-attestations>

	See also the [gh cli](#github-github) entry in the GitHub section for the apt repo and GPG key.


### :simple-git: Git

!!! abstract "Pro Git (PDF/epub)"

	> The entire Pro Git book, written by Scott Chacon and Ben Straub and published by Apress, is available here. All content is licensed under the Creative Commons Attribution Non Commercial Share Alike 3.0 license. Print versions of the book are available on Amazon.com.

	Pulling the PDF or epub to search through all the examples at once will save you time.

	- [git-scm.com/book/en/v2](https://git-scm.com/book/en/v2)
	- [github.com/progit/progit2](https://github.com/progit/progit2)

??? example ".gitignore"

	> Often, you'll have a class of files that you don't want Git to automatically add or even show you as being untracked. These are generally automatically generated files such as log files or files produced by your build system. In such cases, you can create a file listing patterns to match them named `.gitignore`.

	This repo has `.gitignore` templates for numerous languages and projects.

	- <https://github.com/github/gitignore>

	Take from the README of GitHub's gitignore repo:

	> - The [Ignoring Files chapter](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_ignoring) of the [Pro Git](https://git-scm.com/book) book.
	> - The [Ignoring Files article](https://help.github.com/articles/ignoring-files) on the GitHub Help site.
	> - The [gitignore(5)](https://git-scm.com/docs/gitignore) manual page.

??? example "Syncing Upstream Changes"

	If you maintain a fork of a project simply to have a copy you control and don't actually contribute changes back to that project, this is all you need.

	```bash
	# Clone your forked copy (if you don't have a local copy).
	cd ~/src
	git clone git@github.com:straysheep-dev/wazuh-ansible.git
	cd ~/src/wazuh-ansible
	git remote add upstream https://github.com/wazuh/wazuh-ansible.git

	# Copy upstream's release tags to your fork.
	git fetch upstream --tags
	git push origin --tags

	# Branch from the release tag you want. Test it before pushing.
	git switch -c straysheep-dev/<tag> <tag>
	git push -u origin straysheep-dev/<tag>

	# Point the ansible-configs submodule at your branch and move it there.
	cd ~/src/ansible-configs
	git submodule set-branch --branch straysheep-dev/<tag> wazuh
	git submodule update --init --remote wazuh
	git add .gitmodules wazuh
	git commit -S -m "Pin wazuh-ansible to <tag>"
	```

	A sweeping `git submodule update --remote` will always follow the `straysheep-dev/<tag>` branch instead of an untested `main`.

??? example "Dependency Maintenance"

	See [CI/CD notes](./notes/cicd.md).

??? example "Git `--amend` to Rewrite History"

	You can change previous commits, if for example you made a mistake or typo *and have not yet pushed them*.

	[Pro Git: Git Tools - Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

	```bash
	# Make changes, staged those changes, then revise the last commit
	git commit --amend

	# Simply sign the last commit if you forgot to
	git commit -S --amend --no-edit
	```

	> ...amending changes the SHA-1 of the commit. It's like a very small rebase - don't amend your last commit if you've already pushed it.

??? example "Git Rebasing"

	> In Git, there are two main ways to integrate changes from one branch into another: the `merge` and the `rebase`... With the rebase command, you can take all the changes that were committed on one branch and replay them on a different branch... **There is no difference in the end product of the integration, but rebasing makes for a cleaner history. If you examine the log of a rebased branch, it looks like a linear history: it appears that all the work happened in series, even when it originally happened in parallel.**

	In other words, it's cleaner to rebase changes below yours when working with other contributors on the same project.

	- [GitHub Docs: About `git-rebase`](https://docs.github.com/en/get-started/using-git/about-git-rebase)
	- [GitHub Docs: Rebase and Merge Your Commits](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#rebase-and-merge-your-commits)
	- [Pro Git: Git Branching - Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
	- [Github Docs: Pushing Rebased Code to GitHub](https://docs.github.com/en/get-started/using-git/using-git-rebase-on-the-command-line#pushing-rebased-code-to-github)

	When does this happen? Imagine you have a branch with an open PR on an upstream project. If other PR's are being integrated ahead of yours, and collide with any changes you've made in your PR, you'll have a merge conflict. This is an example of that I encountered: <https://github.com/geerlingguy/ansible-role-docker/pull/473>

	So how do you fix it? Using `git rebase`, git rewinds then integrates the new upstream changes commited underneath your work, then replays your edits on top of them. If there are conflicts at this point you must intervene and resolve them with a code editor (`vi`, `nano`, `code`)

	```bash
	# Checkout your branch
	git checkout your-branch

	# Rebase while signing these changes
	git rebase -S main
	```

	Here's where you'll need to resolve any conflicts from the rebase. `git` will walk you through this and show you what commands to run to proceed. Once completed you can sign your commit (if you weren't already prompted) and safely push it to your branch with `--force-with-lease`:

	```bash
	# Sign the commit
	git commit -S -m "Your comment"

	# Safely force push using the 'with lease' option
	git push origin you-branch --force-with-lease
	```

	**Safely Pushing: `--force-with-lease`**

	The [manpage states](https://git-scm.com/docs/git-push#Documentation/git-push.txt---no-force-with-lease):

	> `--force-with-lease` alone, without specifying the details, will protect all remote refs that are going to be updated by requiring their current value to be the same as the remote-tracking branch we have for them.
	>
	> (SNIP)
	>
	> This option allows you to say that you expect the history you are updating is what you rebased and want to replace. If the remote ref still points at the commit you specified, you can be sure that no other people did anything to the ref. It is like taking a "lease" on the ref without explicitly locking it, and the remote ref is updated only if the "lease" is still valid.

	In other words:

	> The protection it offers over `--force` is ensuring that subsequent changes your work wasn't based on aren't clobbered...

	Reading further you'll see that `--force-with-lease=<refname>:<expect>` is the best method to do this, being the most specific. However in many cases simply using `--force-with-lease` seems to be fine.

??? example "Git Signatures"

	You'll need to obtain the public key of the commit. If you don't have it in your keyring, you'll be told the key's fingerprint so you can obtain it. When you obtain it you should use whatever methods are available to verify that's the correct key (e.g. project documentation or key history on a key server).

	Verify commit signatures
	```bash
	git log --show-signature    # You're looking for a gpg signature block in the log
	git verify-commit <commit>  # Check the commit after you obtain and review the public key
	```

	Verify signed tags
	```bash
	git tag
	git verify-tag <tag>
	```

	Clone a specific tag only
	```bash
	git clone '<url>' --branch=<tag>              # Clone up to specified <tag> and all history
	git clone '<url>' --branch=<tag> --depth 1    # Only clones the tag's state, no history
	```

	Remember that tags can be any arbitrary alphanumeric text:

	- `v1.20.0`
	- `2021.3.1`
	- `beta-2.1`


??? example "Git Submodules"

	Submodules allow you to integrate a separate project into another using git. The project included as a submodule becomes version pinned to the commit at the point-in-time it was integrated. It's effectively a nested git repo within what becomes your "superproject", and can be pulled + updated to stay in sync with the submodule's repo. This is easy to do and helps you avoid duplicating work by reusing existing code.

	- <https://git-scm.com/book/en/v2/Git-Tools-Submodules>

	To add a submodule to a repo:

	```bash
	# <submodule-name> can be specified as an option, if you want to change it
	# Otherwise the repo name is used by default
	git submodule add -b <branch> <repo-url> [<submodule-name>]
	```

	This creates the following `.gitmodules` file in the root of your repo:

	```yaml
	[submodule "<submodule-name>"]
        path = <submodule-name>
        url = <repo-url>
		branch = <branch>
	```

	You can manually edit and revise these files.

	**Working on Submodules**

	> There is a `foreach` submodule command to run some arbitrary command in each submodule. This can be really helpful if you have a number of submodules in the same project.

	```bash
	# Example running 'git pull' on all submodules in a repo
	git submodule foreach 'git pull'
	```

	However, ***this does not work well with nested submodules***. Comparing [this post on stackoverflow](https://stackoverflow.com/questions/75104243/git-submodule-update-remote-vs-git-pull-recurse-submodule-vs-git-submod) with the [manpage](https://git-scm.com/docs/git-submodule) helps delineate your options.

	In most cases, when cloning for the first time, or updating a project with one or more submodules, you'll want to use:

	```bash
	# Reinitialize all submodules, you'd do this after cloning a project with submodules
	git submodule update --init --checkout [--recursive]
	git submodule sync [--recursive]

	# If a branch isn't already specified in .gitmodules, you can set it
	git submodule set-branch --branch <branch> ./path/to/submodule

	# Check status of all submodules, including nested projects
	git submodule foreach [--recursive] 'git submodule status [--recursive]'

	# Fetch any missing commits and update the working directory of all submodules
	git submodule foreach [--recursive] '
		git submodule update --init [--checkout] [--recursive]
		git submodule update --remote [--checkout] [--recursive]
	'
	```

	The steps above effectively initialize your current project with the latest changes of all submodules.

	`--checkout` is optional, you can leave the submodule empty with only a reference to the commit.

	`--recursive` is also optional, to recurse into nested submodules. You don't always need this.

	When updating a (super)project's submodules to point to the latest changes:

	```bash
	# --remote will pull in the latest changes of submodules
	git submodule update --remote [--recursive]
	```

	**Deinitializing Submodules**

	If you accidentally cloned a super-project and all of its submodules recursively, you can deinitialize them to undo this. This doesn't actually affect your commit status, even if you just added changes from a submodule to be commited, because it's all tracked by commit hashes over the files themselves.

	```bash
	# -f | --force will remove even submodules with local modifications
	git submodule deinit -f my_submodule/

	# --all will unregister all submodules within the super-project
	git submodule deinit -f --all
	```

	**Cloning Submodules Unauthenticated**

	The safest way will always be over SSH by verifying the remote server's public key. However, if you simply want to clone a project unauthenticated in a test environment without an SSH key that is tied to your GitHub account, you can convert the endpoints to HTTPS. (The goal here is to avoid the `--global` option. GPT5 pointed to these references and provided a number of examples to try locally to work around this.)

	- [Git-Scm: `url.<base>.insteadOf`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-urlbaseinsteadOf)
	- [Git-Scm: git `-c` Option](https://git-scm.com/docs/git#Documentation/git.txt--cnamevalue)
	- [Git Submodules Equivalent of `url.insteadOf`](https://stackoverflow.com/questions/44788335/git-submodules-equivalent-for-url-insteadof#51920532)

	This first example is ***required*** to (easily) initialize all submodules over HTTPS:

	```bash
	git clone "${git_repo}"
	cd "${git_repo##*/}"
	git -c url.https://github.com/.insteadof=ssh://git@github.com/ \
		-c url.https://github.com/.insteadof=git@github.com: \
		submodule update --init --checkout --recursive
	```

	This second example sets this change at the local project configuration level per-submodule going forward, now that each submodule has been initialized, since the previous change is not persistant and is used to quickly "init" all submodules:

	```bash
	# Set the change for each submodule at the project level after initializing
	git submodule foreach --recursive \
		'git config url.https://github.com/.insteadof ssh://git@github.com/
		git config url.https://github.com/.insteadof git@github.com:'

	# Confirm HTTPS is in use
	git submodule foreach --recursive 'git fetch -v'
	```

	This will recursively checkout all submodules of a project, changing the SSH url to HTTPS.

	**Using Tags in Submodules**

	Submodules are "pinned" to a branch (technically a commit hash). This makes working with tags both less clear, but equally straight forward depending on what you want to do.

	- [git-scm.com: Working with Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
	- [git-scm.com: Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)

	This section will use a real example that's public. I worked through this by cross referencing examples Google and ChatGPT returned with what's covered in the Git documentation. The goal was to maintain a fork of the [wazuh-ansible](https://github.com/wazuh/wazuh-ansible) repo, that I will point to the latest release tag as [a submodule in my ansible-configs repo](https://github.com/straysheep-dev/ansible-configs/commit/0a12aaa96bdfbf67cc57a2403b05e52d7a80d36e).

	The wazuh-ansible releases are based on tags, not branches. Submodules prefer using branches to track commits, not tags. In this case it makes sense to checkout the tag in my fork as a dedicated branch (something like `<username>/latest-tag`) that the submodule will always point to. In other words, whenever a new tag is released, you're adding that commit data to the same `<username>/latest-tag` branch the submodule will track. You could also create branches for each tag if that makes more sense, but the submodule will need to be updated to track that branch.

	```bash
	# Clone your fork
	git clone git@github.com:straysheep-dev/wazuh-ansible.git

	# Add the upstream source as a remote
	git remote add upstream git@github.com:wazuh/wazuh-ansible.git

	# Fetch the latest stable release tag (you'll repeat this to update to the latest tag)
	# As of the time of writing that's v4.14.0
	git fetch upstream tag v4.14.0

	# Push that tag to your fork (it seems to become aware of all tags at this point)
	git push origin v4.14.0
	```

	Create a branch that you'll use to track the latest release tag. This stays the same, and allows you to pull in future tags without needing to change which branch the submodule tracks.

	```bash
	# Checkout the tag, and simultaneously create the branch you want to use to track the latest tag commit
	git checkout -b <branch> <tag>
	git checkout -b straysheep-dev/latest-tag v4.14.0
	```

	Now add the submodule, pointing it to your branch that will track the latest tag release going forward (`straysheep-dev/latest-tag`):

	```bash
	# Add your fork + custom branch as a submodule
	git submodule add -b <branch> <url> <local-path>
	git submodule add -b straysheep-dev/latest-tag git@github.com:straysheep-dev/wazuh-ansible.git install_wazuh
	```

	Now any time you need to update that branch to a later tag as new tags are released, you're pulling any new tag data into that same `<username>/latest-tag` branch.

**Security Advisories**

??? warning "CVE-2025-48384"

	> When reading a config value, Git strips any trailing carriage return and line feed (CRLF). When writing a config entry, values with a trailing CR are not quoted, causing the CR to be lost when the config is later read. When initializing a submodule, if the submodule path contains a trailing CR, the altered path is read resulting in the submodule being checked out to an incorrect location. If a symlink exists that points the altered path to the submodule hooks directory, and the submodule contains an executable post-checkout hook, the script may be unintentionally executed after checkout. This vulnerability is fixed in v2.43.7, v2.44.4, v2.45.4, v2.46.4, v2.47.3, v2.48.2, v2.49.1, and v2.50.1.

	- <https://nvd.nist.gov/vuln/detail/CVE-2025-48384>
	- <https://github.com/git/git/security/advisories/GHSA-vwqx-4fm8-6qc9>


### :fontawesome-solid-gears: CI/CD

!!! abstract "Continuous Integration, Continuous Deployment"

	These concepts have their own dedicated posts with ready-to-use examples.

	- [CI/CD](notes/cicd.md)
	- [Linting Code](notes/linting.md)


### :material-shield-key: SOPS

!!! abstract "SOPS"

	> SOPS is an editor of encrypted files that supports YAML, JSON, ENV, INI and BINARY formats and encrypts with AWS KMS, GCP KMS, Azure Key Vault, age, and PGP.

	- <https://github.com/getsops/sops>

???	success "Verifying Integrity"

	SOPS has an extensive series of checks you can do to validate the release files are authentic and haven't been tampered with. An SBOM is also provided with each release.

??? example "Ansible Collection"

	SOPS is available by default as a community collection in the standard Ansible package. Review [Protecting Ansible Secrets with SOPS](https://docs.ansible.com/projects/ansible/latest/collections/community/sops/docsite/guide.html) for a quick-start guide.

	SOPS is better suited for complex environments over an Ansible Vault file because it can encrypt comments and values in files while leaving the mapping keys visible within structured data like YAML, JSON, INI and ENV.

	If you have Ansible already installed on a controller or node, you can [easily install SOPS from your package manager or GitHub using the built-in role](https://docs.ansible.com/projects/ansible/latest/collections/community/sops/docsite/guide.html#installing-sops) via the two convenience playbooks (below).

	```bash
	# Install SOPS on Ansible controller
	ansible-playbook --ask-become-pass community.sops.install_localhost

	# Install SOPS on remote servers
	echo "Enter Vault Password"; read -r -s vault_pass; export ANSIBLE_VAULT_PASSWORD=$vault_pass
	ansible-playbook community.sops.install --inventory ~/.inventory.yml -e "@~/.vault.yml" --vault-pass-file <(cat <<<$ANSIBLE_VAULT_PASSWORD)
	```

??? success "Best Practices"

	The documented usage covers (what I read as) three layers:

	- setting the environment variable `SOPS_AGE_KEY_FILE`;
	- setting the `SOPS_AGE_KEY` environment variable;
	- providing a command to output the age keys by setting the `SOPS_AGE_KEY_CMD` environment variable.

	SOPS automatically reads from `~/.config/sops/age/keys.txt`. This seems to be fine to get started with on trusted / locked down machines for devops or automated workflows. The next step up from that would be using a granularly-scoped vault to retrieve the `age` secret dynamically via the `SOPS_AGE_KEY_CMD` environment variable. Keys in this scenario can be rotated too without needing to rotate all of the encrypted secrets. Neither of these methods prevent a root process on that host from compromising the key or it's secrets at the moment of decryption, in which case, all secrets should be rotated. However, it greatly limits (and through a vault, audits) the potential reach of the damage through what are effectively layers of abstraction.

	The ideal (Ansible) setup seems to be a dedicated, locked down host (the controller node), storing the secrets and/or with vault access, to launch automated workflows on other machines remotely. The machines with the highest chance to be compromised only ever contain their own secrets in memory temporarily and have no access to the controller node or other secrets. This is similar to what cloud provider's key management services do, where specific secrets are provided just-in-time.

	This is discussed in more detail here: <https://getsops.io/docs/#the-initial-trust>

??? success "Usage"

	It's recommended to use [`age`](https://github.com/FiloSottile/age) with SOPS for encryption.

	Example workflow to convert an existing inventory.yaml file to an age-encrypted file via SOPS:

	```bash
	# SOPS uses predictable config folder paths, create one on Linux
	mkdir -p $HOME/.config/sops/age/

	# Generate an age public / private key pair
	age-keygen -o $HOME/.config/sops/age/keys.txt
	# Obtain public key
	age_pubkey="$(grep -i public $HOME/.config/sops/age/keys.txt | awk '{print $4}')"

	# Create a SOPS copy of an existing inventory file
	sops encrypt --age "$age_pubkey" inventory.yaml > inventory.enc.yaml

	# Assuming your inventory previously referenced an Ansible vault with variables,
	# you can now write those secrets into the inventory.enc.yaml file that's
	# protected with SOPS and age.
	export EDITOR='nano'
	sops inventory.enc.yaml

	# You can also use a text editor to write key mappings into an encrypted SOPS file!
	nano inventory.enc.yaml
	# Then add the secrets later with SOPS
	sops inventory.enc.yaml
	```

	From here, review [Passing Secrets to other Processes](https://github.com/getsops/sops?tab=readme-ov-file#220passing-secrets-to-other-processes) for some useful examples on shell scripting and automation.

	⚠️ **IMPORTANT**: Single quotes are required to pass sops variables down to the new process so they aren't interpretted by the current shell. Existing variables must be passed over using `export MY_VAR`.

	```bash
	# Prints secrets to stdout to confirm values
	sops decrypt ~/.config/secrets.enc.yaml

	# Launch a shell with the secrets available in its environment
	sops exec-env ~/.config/secrets.enc.yaml "bash"

	# Use curl headlessly, assumes my_user and my_pass are defined in my_app.enc.yaml
	SOPS_SECRET_FILE="$HOME/.config/my_app.enc.yaml"
	export URL='https://localhost:8080'
	sops exec-env "${SOPS_SECRET_FILE}" 'curl -sS -k -u "${my_user}:${my_pass}" "${URL}/some/api?querry"'
	```

	> Additionally, on unix-like platforms, both exec-env and exec-file support dropping privileges before executing the new program via the --user <username> flag. This is particularly useful in cases where the encrypted file is only readable by root, but the target program does not need root privileges to function.

	There's more that can be done with `exec-env` and `exec-file`. These are detailed further in that README.


### :material-file-key: age

!!! abstract "age"

	> A simple, modern and secure encryption tool (and Go library) with small explicit keys, no config options, and UNIX-style composability.

	- <https://github.com/FiloSottile/age>

	See the GitHub README for an overview and quick-start on usage. This is the recommended encryption tool to use with [SOPS](https://github.com/getsops/sops) instead of GPG.

	```bash
	# Ubuntu 22.04+
	sudo apt install age

	# Fedora 33+
	sudo dnf install age
	```


### :simple-github: GitHub

!!! abstract "Platform Information"

	- [GitHub's SSH Key Fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)
	- [GitHub's Public GPG Key: 9684 79A1 AFF9 27E3 7D1A 566B B569 0EEE BB95 2194](https://github.com/web-flow.gpg)

??? example ":octicons-terminal-16: gh cli"

	> `gh` is GitHub on the command line. It brings pull requests, issues, and other GitHub concepts to the terminal next to where you are already working with git and your code.

	- <https://github.com/cli/cli>
	- GPG Key File:
		- [0x23F3D4EA75716059](https://keyserver.ubuntu.com/pks/lookup?search=2C61+0620+1985+B60E+6C7A++C873+23F3+D4EA+7571+6059&fingerprint=on&op=index)
		- <https://cli.github.com/packages/githubcli-archive-keyring.gpg>

	```txt
	pub   rsa4096/0x23F3D4EA75716059 2022-09-06 [SC] [expires: 2026-09-05]
		Key fingerprint = 2C61 0620 1985 B60E 6C7A  C873 23F3 D4EA 7571 6059
	uid                             GitHub CLI <opensource+cli@github.com>
	sub   rsa4096/0xE5FAF19590714157 2022-09-06 [E] [expires: 2026-09-05]
	```

??? example ":simple-githubactions: GitHub-hosted runners"

	> GitHub offers hosted virtual machines to run workflows. The virtual machine contains an environment of tools, packages, and settings available for GitHub Actions to use.

	Docker is one of the tools that is preinstalled on GitHub's hosted runners. The [runner-images](https://github.com/actions/runner-images?tab=readme-ov-file#available-images) repo linked below details all software available to each runner image.

	- [GitHub: GitHub Hosted Runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners)
	- [GitHub: Runner Images & Preinstalled Software](https://github.com/actions/runner-images?tab=readme-ov-file#available-images)
	- [GitHub: Configure Working Path and Shell for CI](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/set-default-values-for-jobs)

	See the section below on [Github Actions](#github-actions)

??? example "GitHub README Customization"

	**Custom Stat Cards**

	- [How can I add GitHub stats to my profile?](https://github.com/orgs/community/discussions/61477)
	- [GitHub README Stats](https://github.com/anuraghazra/github-readme-stats)


#### :simple-githubactions: GitHub Actions { #github-actions }

??? example "checkout"

	> Checkout a Git repository at a particular version

	This is the most essential GitHub action and is usually the first step, checking out a repo (often the repo iteself) to run workflows.

	- <https://github.com/marketplace/actions/checkout>

??? example "setup-python"

	- [github.com/actions/setup-python](https://github.com/actions/setup-python)

??? example "setup-go"

	- [github.com/actions/setup-go](https://github.com/actions/setup-go)

??? example "setup-node"

	- [github.com/actions/setup-node](https://github.com/actions/setup-node)

??? example "ansible-lint"

	> Run Ansible Lint

	- <https://github.com/marketplace/actions/run-ansible-lint>

??? question "trufflehog-oss"

	> Find and verify leaked credentials in your source code

	- <https://github.com/marketplace/actions/trufflehog-oss>


### :material-microsoft-visual-studio-code: VSCode

!!! abstract "VSCode"

	> The open source AI code editor.

	- <https://github.com/microsoft/vscode>
	- <https://code.visualstudio.com/>

	Possibly the most popular code editor. It's lighter weight than Visual Studio, cross-platform, and still very feature rich with built-in support for git, visual diff similar to GitHub, and other dev(ops) operations. Use it as a frontend to connect to a remote developer server, integrate with various AI tools, and more.

	From a security perspective, the extensions marketplace and remote automation capabilities make it an interesting attack vector for secrets theft, malware deployment, and even direct C2 communications.

??? note "Settings JSON File"

	[Settings JSON File](https://code.visualstudio.com/docs/configure/settings#_settings-json-file)

	- Windows `%APPDATA%\Code\User\settings.json`
	- macOS `$HOME/Library/Application\ Support/Code/User/settings.json`
	- Linux `$HOME/.config/Code/User/settings.json`

??? question "Search vs Find in Folder"

	It's often useful, if you have all of your projects under a `~/src` directory, to open that folder so all of your projects are accessible in the explorer pane.

	**Search** allows you to search through everything in the explorer pane, as well as conduct find-and-replace operations.

	**Find in Folder** can do the same, and is available by right-clicking any folder in the explorer pane to **limit your search to just that path**.


### :material-ansible: Ansible

!!! abstract "Ansible"

	Most of my Ansible notes were a part of the README over at my [straysheep-dev/ansible-configs](https://github.com/straysheep-dev/ansible-configs) repo. These have moved to their own post on this blog: [straysheep.dev/blog/ansible](https://straysheep.dev/blog/2023/08/20/simple-ansible-ansible/).

	With that said, the most general and useful notes or links can be found here.

	- [Ansible GitHub](https://github.com/ansible/ansible)
	- [Installing `ansible`](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
	- [Installing `anisble-lint`](https://ansible.readthedocs.io/projects/lint/installing/)
	- [`ansible-lint` Rules](https://ansible.readthedocs.io/projects/lint/rules/)

??? example "Ansible-Galaxy"

	This is the suggested way to share and run roles or collections. Though you ***can*** run them using local paths, you're meant to reference them using a fully-qualified-name (FQN in Ansible terms).

	- [Ansible-Galaxy](https://galaxy.ansible.com/ui/)
	- [Ansible-Galaxy User Guide (`ansible-galaxy`)](https://docs.ansible.com/ansible/devel/galaxy/user_guide.html)
	- [Ansible-Galaxy User Guide (Platform and API)](https://ansible.readthedocs.io/projects/galaxy-ng/en/latest/community/userguide.html#servers)
	- [Create Ansible Roles or Collections](https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html#role-init)
	- [Role Naming Conventions](https://docs.ansible.com/ansible/devel/dev_guide/developing_collections_structure.html#roles-directory)


	When creating roles that will be published, you'll need to fill out the `meta.yml` details:

	- [Role Meta: Supported Platforms (GH Issue: 52)](https://github.com/ansible/galaxy/issues/52)
	- [Role Meta: Supported Platforms (`ansible-lint` schema)](https://github.com/ansible/ansible-lint/blob/main/src/ansiblelint/schemas/meta.json)

	The documentation (at the time of writing) suggested making an `~/.ansible.cfg` to target the beta galaxy_ng server, however this is no longer working (in other words, the galaxy_ng server is no longer in beta and is now the default). It seems the best way to do this is by providing your API key on the command line, through an environment variable:

	```bash
	echo "Enter Galaxy API Token"; read -r -s ansible_galaxy_token; export ANSIBLE_GALAXY_TOKEN=$ansible_galaxy_token
	# [type or paste your key, it won't echo or show up in your bash history]
	ansible-galaxy role import -vvv --token $ANSIBLE_GALAXY_TOKEN <github-username> <ansible-role-my_repo>
	```

	The above command will add (import) a role from your GitHub, to your own Ansible-Galaxy namespace, so that others can download and install it directly from the `ansible-galaxy` command.

??? example "Molecule"

	> Molecule aids in the development and testing of Ansible content: collections, playbooks and roles.

	Discovered by reviewing [geerlingguy's ansible-role-docker ci.yml file](https://github.com/geerlingguy/ansible-role-docker/blob/master/.github/workflows/ci.yml).

	- <https://github.com/ansible/molecule>
	- <https://ansible.readthedocs.io/projects/molecule/>

??? example "Ansible for DevOps"

	> This repository contains Ansible examples developed to support different sections of Ansible for DevOps, a book on Ansible by Jeff Geerling.
	>
	> Many examples use Vagrant, VirtualBox, and Ansible to boot and configure VMs on your local workstation.
	>
	> Not all playbooks follow all of Ansible's best practices, as they illustrate particular Ansible features in an instructive manner.

	- <https://github.com/geerlingguy/ansible-for-devops>

??? example "deb822_repository Module"

	- [Add and remove deb822 formatted repositories](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/deb822_repository_module.html)

	This appears to be the newest module in core that replaces the deprecated [apt_key](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/apt_key_module.html) module. You can read more about Debian third-party repository standards [here](https://wiki.debian.org/DebianRepository/UseThirdParty).

??? example "pfsensible"

	Ansible modules for managing a pfSense firewall.

	- <https://github.com/pfsensible/core>


### :simple-docker: Docker

!!! example "Docker Hub"

	> Docker Hub simplifies development with the world's largest container registry for storing, managing, and sharing Docker images. By integrating seamlessly with your tools, it enhances productivity and ensures reliable deployment, distribution, and access to containerized applications. It also provides developers with pre-built images and assets to speed up development workflows.

	- <https://hub.docker.com/>
	- <https://docs.docker.com/docker-hub/>
	- [Official & Verified Images](https://hub.docker.com/search?badges=official%2Cverified_publisher)

??? example "setup-docker-action"

	> GitHub Action to set up (download and install) Docker CE. Works on Linux, macOS and Windows.
	>
	> This action is useful if you want to pin against a specific Docker version or set up a custom daemon configuration or if Docker is not available on your runner. If you're using GitHub-hosted runners on Linux or Windows, Docker is already up and running, so it might not be necessary to use this action.

	- <https://github.com/docker/setup-docker-action>

??? example "Docker SDK for Python"

	> A Python library for the Docker Engine API. It lets you do anything the docker command does, but from within Python apps - run containers, manage containers, manage Swarms, etc.

	- <https://github.com/docker/docker-py>
	- [Ansible for Devops: Molecule Examples](https://github.com/geerlingguy/ansible-for-devops/tree/master/molecule)


**Security Advisories**

??? warning "CVE-2025-9074"

	> A vulnerability was identified in Docker Desktop that allows local running Linux containers to access the Docker Engine API via the configured Docker subnet, at 192.168.65.7:2375 by default. This vulnerability occurs with or without Enhanced Container Isolation (ECI) enabled, and with or without the "Expose daemon on tcp://localhost:2375 without TLS" option enabled. This can lead to execution of a wide range of privileged commands to the engine API, including controlling other containers, creating new ones, managing images etc. In some circumstances (e.g. Docker Desktop for Windows with WSL backend) it also allows mounting the host drive with the same privileges as the user running Docker Desktop.

	- <https://nvd.nist.gov/vuln/detail/CVE-2025-9074>

### :simple-hashicorp: HashiCorp

!!! abstract "HashiCorp Utilities"

	> Use infrastructure as code to build, deploy, and manage the infrastructure that underpins cloud applications.

	Validate your installs with one of these public keys:

	- [HashiCorp public keys](https://www.hashicorp.com/trust/security) `C874 011F 0AB4 0511 0D02 1055 3436 5D94 72D7 468F`
	- [HashiCorp public keys on keybase.io](https://keybase.io/hashicorp) `C874 011F 0AB4 0511 0D02 1055 3436 5D94 72D7 468F`
	- [HashiCorp apt gpg key](https://apt.releases.hashicorp.com/gpg) `D55C 0D1A C78A 8D81 26CB 631C FC9C A96A CA02 6560`
	- [How to Verify a Hashicorp Binary](https://developer.hashicorp.com/well-architected-framework/operational-excellence/verify-hashicorp-binary)

??? example "Packer"

	> Packer is a tool that lets you create identical machine images for multiple platforms from a single source template. Packer can create golden images to use in image pipelines.

	- <https://developer.hashicorp.com/packer>

	Packer literally builds virtual machines images. Think of installing Kali or Windows from the ISO manually in VMware, Hyper-V, VirtualBox, QEMU, or anywhere else (supported by packer). Packer actually automates those steps, even down to the boot key presses so you can build and configure a VM with zero interaction. You can see this happen in real time if you aren't running packer in headless mode. The VM GUI window will open as if you were doing the install yourself, and you can watch it run.

	To really utilize packer, you'll need to learn and implemenet (depending on the OS and technology available) cloud-init, autoinstall, preseed, or similar auto-provisioning mechanisms so you don't have to manually intervene.

	You can also post-process the install with additional shell commands, scripts, Ansible playbooks, and more.

	The resulting images can be imported into a hypervisor, sent to a cloud provider as the disk image for a cloud VM, or converted into a Vagrant box image.

??? example "Vagrant"

	> Vagrant is the command line utility for managing the lifecycle of virtual machines. Isolate dependencies and their configuration within a single disposable and consistent environment.

	- <https://developer.hashicorp.com/vagrant>

??? example "Terraform"

	> Terraform is an infrastructure as code tool that lets you build, change, and version infrastructure safely and efficiently. This includes low-level components like compute instances, storage, and networking; and high-level components like DNS entries and SaaS features.

	- <https://developer.hashicorp.com/terraform>


### :simple-python: Python

!!! abstract "Overview, Install, and Usage"

	- [https://www.python.org/](https://www.python.org/)
	- [Documentation](https://docs.python.org/)
	- [What is Python?](https://docs.python.org/3/faq/general.html#what-is-python)

	> Python is an interpreted, interactive, object-oriented programming language. It incorporates modules, exceptions, dynamic typing, very high level dynamic data types, and classes. It supports multiple programming paradigms beyond object-oriented programming, such as procedural and functional programming. Python combines remarkable power with very clear syntax. It has interfaces to many system calls and libraries, as well as to various window systems, and is extensible in C or C++. It is also usable as an extension language for applications that need a programmable interface. Finally, Python is portable: it runs on many Unix variants including Linux and macOS, and on Windows.

	**Installing Python**

	- [python.org: Windows Binaries](https://www.python.org/downloads/windows/)
	- [python.org: GPG Signing Keys](https://www.python.org/downloads/)

	**Verifying PGP Signatures**

	Windows binaries are already signed and can be reviewed with [sigcheck.exe](https://learn.microsoft.com/en-us/sysinternals/downloads/sigcheck), however you can also use GPG to verify the detached signature. You'll use [Steve Dower's PGP key](https://keybase.io/stevedower/pgp_keys.asc?fingerprint=7ed10b6531d7c8e1bc296021fc624643487034e5) to verify Windows binaries.

	```txt
	pub   rsa4096/0xFC624643487034E5 2015-04-06 [SC]
		Key fingerprint = 7ED1 0B65 31D7 C8E1 BC29  6021 FC62 4643 4870 34E5
	uid                             Steve Dower (Python Release Signing) <steve.dower@microsoft.com>
	sub   rsa4096/0xE314D10907F87583 2015-04-06 [E]
	```

!!! tip "Managing Python Versions"

	Currently, [`pyenv`](https://www.kali.org/docs/general-use/using-eol-python-versions/) is the best solution for `python2` support. This is a common need for older pentesting tools.

	[`uv` only supports python3](https://docs.astral.sh/uv/concepts/python-versions/), but is the best way to manage multiple modern python versions on a system.

??? tip ":simple-python: uv"

	> An extremely fast Python package and project manager, written in Rust.

	> A single tool to replace pip, pip-tools, pipx, poetry, pyenv, twine, virtualenv, and more.

	- <https://github.com/astral-sh/uv>
	- <https://docs.astral.sh/uv/>

	[Prevent packages published more recently than a certain number of days from installing](https://docs.astral.sh/uv/reference/settings/#exclude-newer) (supply-chain protection), install other python versions for specific packages, and more; necessities for pentesting or security tooling.

	Verify GitHub artifact attestations with `gh` (or likely you can use cosign to check as well).

	**Basic Usage**

	```bash
	# Install a tool (latest version
	uv tool install zensical

	# Exact version, two spellings, pins the version
	uv tool install "zensical==0.0.59"
	uv tool install zensical@0.0.59        # shorthand for ==

	# List installed tools
	uv tool list

	# Upgrade all tools, constrained based on pinned versions, does not have a `--force` option
	uv tool upgrade --all

	# Pin the community package. It decides which ansible-core it pulls in.
	uv tool install --with-executables-from ansible-core "ansible<14"
	uv tool install --with-executables-from ansible-core ansible==13.0.0
	uv tool install --with-executables-from ansible-core "ansible~=13.0"

	# Pin ansible-core directly. --with adds a constraint to the same environment
	# and --with-executables-from still exposes its binaries.
	uv tool install --with-executables-from ansible-core --with "ansible-core<2.22" ansible

	# Add pinned companions (collections' Python deps, molecule, docker SDK) alongside.
	# This is an example only, molecule should use a uv venv.
	uv tool install --with-executables-from ansible-core \
		--with "ansible-core<2.22" \
		--with "docker>=7,<8" \
		--with "molecule~=25.0" \
		ansible

	# Upper bound / range / compatible release
	uv tool install "ansible-lint<27"
	uv tool install "ansible-lint>=26.1,<27"
	uv tool install "ansible-lint~=26.1"       # >=26.1, <27

	# Change the version of a tool that's already installed
	uv tool install --force "ansible-core<2.22"
	uv tool install ansible-core@latest        # Drop the pin, take the newest

	# Pin a companion package inside the tool's environment
	uv tool install ansible-lint --with "ansible-core<2.22"

	# Pin which Python version the tool runs on
	uv tool install --python 3.14 "ansible-core<2.22"

	# Run a specific version once, without installing it
	uvx ansible-lint@26.1.0 --version
	uvx --from "ansible-lint<27" ansible-lint --version

	# To check and maintain what you've set:
	uv tool list --show-version-specifiers     # Installed versions and the constraint each was installed with
	uv tool upgrade ansible-lint               # Newest version that still fits the stored constraint
	uv tool upgrade --all
	uv tool uninstall ansible-lint
	```

	`uv` can create virtual environments. By default, `uv` creates isolated environments for single tool installs, so for tools like `molecule` that need access to other python tools and libraries to function, you'll need to drop everything into a venv so they can work together.

	```bash
	# Create and install
	uv venv ~/.venvs/molecule-dev
	source ~/.venvs/molecule-dev/bin/activate
	uv pip install ansible molecule "molecule-plugins[docker]" docker
	```

	To upgrade and maintain packages in a `uv` venv:

	```bash
	# See what's stale, to be upgraded
	uv pip list --outdated

	# Upgrade everything installed (uv has no single "upgrade all" for pip-style venvs)
	uv pip list --format=freeze | cut -d= -f1 | xargs uv pip install --upgrade

	# If you keep a requirements.txt with the top-level packages, this is cleaner
	uv pip install --upgrade -r requirements.txt

	# uv sync ensures the environment matches the project's lock file (pyproject.toml and uv.lock),
	# adding what's missing and removing what shouldn't be there.
	uv sync --upgrade
	```

??? example ":simple-python: pip"

	- [Installing pip](https://pip.pypa.io/en/stable/installing/)
	- [python.org: Installing pip Using Package Managers](https://packaging.python.org/en/latest/guides/installing-using-linux-tools/#installing-pip-setuptools-wheel-with-linux-package-managers)
	- [python.org: Installing Packages via pip](https://packaging.python.org/en/latest/tutorials/installing-packages/#ensure-you-can-run-pip-from-the-command-line)
	- [github.com/pypa](https://github.com/pypa)

	Install using built in method (Not recommended on Ubuntu)

	```bash
	python3 -m ensurepip
	```

	Install from package managers (Recommended on Debian and Fedora OS's, the package is always named `python3-pip`):

	```bash
	# apt
	sudo apt install python3-pip

	# dnf
	sudo dnf install python3-pip
	```

	*Why install from apt on Ubuntu?*

	- [Ansible: Ensure pip is Available](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#ensuring-pip-is-available)
	- [python.org: Installing Using Linux Tools](https://packaging.python.org/en/latest/guides/installing-using-linux-tools/)
	- [python.org: Installing Using Linux Tools (Debian/Ubuntu)](https://packaging.python.org/en/latest/guides/installing-using-linux-tools/#debian-ubuntu-and-derivatives)

	> *ensurepip is disabled in Debian/Ubuntu for the system python.*

??? abstract ":simple-python: PEP"

	- [https://peps.python.org/](https://peps.python.org/)

	> PEP stands for Python Enhancement Proposal. A PEP is a design document providing information to the Python community, or describing a new feature for Python or its processes or environment. The PEP should provide a concise technical specification of the feature and a rationale for the feature.
	>
	> We intend PEPs to be the primary mechanisms for proposing major new features, for collecting community input on an issue, and for documenting the design decisions that have gone into Python. The PEP author is responsible for building consensus within the community and documenting dissenting opinions.
	>
	> Because the PEPs are maintained as text files in a versioned repository, their revision history is the historical record of the feature proposal. This historical record is available by the normal git commands for retrieving older revisions, and can also be browsed on [GitHub](https://github.com/python/peps).


### :fontawesome-brands-golang: Go

!!! abstract "Project source and install instructions"

	> Go is an open source project developed by a team at Google and many contributors from the open source community. Go is distributed under a BSD-style license.

	Taken from the README:

	> Official binary distributions are available at <https://go.dev/dl/>.
	>
	> After downloading a binary release, visit <https://go.dev/doc/install> for installation instructions.
	>
	> Our canonical Git repository is located at <https://go.googlesource.com/go>.
	> There is a mirror of the repository at <https://github.com/golang/go>.

	Additionally, note that <https://golang.org/> is the older domain before it was updated to go.dev.

	The [frequently asked questions page](https://go.dev/doc/faq) has information on why Go was made, the goals of the project, and some history.


### :simple-nodedotjs: JavaScript

!!! abstract "Node.js, `nvm`, `npm`"

	Node.js is a JavaScript runtime. Similar to Python, `npm` is the package manager, `nvm` is used to manage multiple versions of Node.js itself, and so on.

	- [Official Node.js Domains](https://nodejs.org/en/about#official-nodejs-domains)
	- [nvm](https://github.com/nvm-sh/nvm) (Node Version Manager) + ([Ansible deployment](https://github.com/nvm-sh/nvm#ansible))
	- [nodejs.org/download](https://nodejs.org/download/release/) (Obtain binaries and signatures)
	- [github.com/nodejs/release-keys](https://github.com/nodejs/release-keys/) (Git repo of all signing keys for reference)
	- [Importing current release keys](https://github.com/nodejs/node#release-keys) + [release-keys/keys.list](https://github.com/nodejs/release-keys/blob/main/keys.list)

	**Install**

	`nvm` is the way Node.js recommends you install and manage node versions for development. You're primarily relying on TLS verification here, as the installer does not check detached signatures. We can do that manually after.

	First, obtain the latest version string:

	```bash
	# Use wget to python, skip curl and jq dependencies
	node_version="$(wget -q -O - https://nodejs.org/dist/index.json | python3 -c '
	import json, sys
	releases = json.load(sys.stdin)
	print(next(r["version"] for r in releases if r["lts"]))
	')"

	node_major_version="${node_version#v}"          # remove the v -> "24.18.0"
	node_major_version="${node_major_version%%.*}"  # print major version number "24"
	```

	Install using `nvm` under `~/.nvm`, replacing a [pipe to bash](https://nodejs.org/en/download) with `git clone`:

	```bash
	if ! [[ -d ~/src ]]; then
		mkdir -p ~/src
	fi
	cd ~/src || exit 1
	git clone https://github.com/nvm-sh/nvm.git
	cd nvm || exit 1

	# Run the installer locally, after reviewing
	bash ./install.sh

	# in lieu of restarting the shell
	\. "$HOME/.nvm/nvm.sh"

	# Download and install Node.js, it will check the sha256sums but not
	# the detached signatures.
	nvm install "${node_major_version}"

	# Verify the Node.js version:
	node -v # Should print "v24.X.Y".

	# Verify npm version:
	npm -v # Should print "X.Y.Z".
	```

	You can actually verify the signatures after the fact if you wish. Follow the steps below.

	```bash
	# Obtain any and all current signing keys, you can do this using the steps
	# detailed here: https://github.com/nodejs/release-keys
	cd ~/src || exit 1
	git clone https://github.com/nodejs/release-keys

	# Alternatively, you can obtain each key individually. Use the fingerpints
	# below for automation or reference.
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 5BE8A3F6C8A5C01D106C0AD820B1A390B168D356 # Antoine du Hamel
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys DD792F5973C6DE52C432CBDAC77ABFA00DDBF2B7 # Juan Jose Arboleda
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys CC68F5A3106FF448322E48ED27F5E38D5B0A215F # Marco Ippolito
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 8FCCA13FEF1D0C2E91008E09770F7A9A5AE15600 # Michael Zasso
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4 # Rafael Gonzaga
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys C82FA3AE1CBEDC6BE46B9360C43CEC45C17AB93C # Richard Lau
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 108F52B48DB57BB0CC439B2997B01419BD92F80A # Ruy Adorno
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys 655F3B5C1FB3FA8D1A0CA6BDE4A7D232B936D2FD # Stewart X Addison
	gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-keys A363A499291CBBC940DD62E41F10027AF002F8B0 # Ulises Gascon

	# Obtain the binaries + signature files
	node_version="$(node -v)"
	os=$(uname -s | tr '[:upper:]' '[:lower:]')
	arch=$(uname -m)
	case "$arch" in
		x86_64|amd64) arch="x64" ;;
		aarch64|arm64) arch="arm64" ;;
	esac
	cd ~/.nvm/.cache/bin/node-"$node_version"-"$os"-"$arch" || exit 1
	wget https://nodejs.org/download/release/"$node_version"/SHASUMS256.txt.sig
	wget https://nodejs.org/download/release/"$node_version"/SHASUMS256.txt

	# Check the hashes
	sha256sum -c ./SHASUMS256.txt --ignore-missing

	# Verify the signatures
	if [[ -d ~/src/release-keys/gpg ]]; then
		GNUPGHOME=~/src/release-keys/gpg \
			gpg --verify --keyid-format long ./SHASUMS256.txt.sig ./SHASUMS256.txt
	fi
	```


### :lucide-chart-no-axes-gantt: YAML

!!! abstract "YAML Ain't Markup Language"

	> YAML is a human-friendly data serialization language for all programming languages.

	- <https://yaml.org/>
	- <https://yaml.org/spec/1.2.2/>
	- <https://github.com/yaml>
	- <https://en.wikipedia.org/wiki/YAML>

	Used heavily in [Ansible](https://docs.ansible.com/projects/lint/rules/yaml/?h=yaml), and various configuration files.

### :lucide-braces: Jinja

!!! abstract "Jinja Templating Engine"

	> Jinja is a fast, expressive, extensible templating engine. Special placeholders in the template allow writing code similar to Python syntax. Then the template is passed data to render the final document.

	- <https://github.com/pallets/jinja/>
	- [Jinja Template Documentation](https://jinja.palletsprojects.com/en/stable/templates/)

## :material-information-variant-circle: Information Technology

??? tip "RFC"

	Request for Comments.

	Get the full story on the [about page](https://www.rfc-editor.org/about/), but effectively RFC's are published and reviewed documentation that can include information about various internet standards.

	- <https://www.rfc-editor.org/retrieve/>

??? info "IETF"

	Internet Engineering Task Force.

	> The Internet Engineering Task Force (IETF), founded in 1986, is the premier standards development organization (SDO) for the Internet. The IETF makes voluntary standards that are often adopted by Internet users, network operators, and equipment vendors, and it thus helps shape the trajectory of the development of the Internet. But in no way does the IETF control, or even patrol, the Internet.

	- <https://www.ietf.org/>

??? info "InterNIC"

	Public Information Regarding Internet Domain Name Registration Services.

	> InterNIC is a registered service mark of the U.S. Department of Commerce. It is licensed to the Internet Corporation for Assigned Names and Numbers, which operates this web site.

	- <https://www.internic.net>
	- [Named root-hints file, use curl or wget](https://www.internic.net/domain/named.root)

??? info "ICANN"

	The Internet Corporation for Assigned Names and Numbers.

	> ICANN's mission is to help ensure a stable, secure, and unified global Internet. To reach another person on the Internet, you need to type an address - a name or a number - into your computer or other device. That address must be unique so computers know where to find each other.
	>
	> ICANN helps coordinate and support these unique identifiers across the world. ICANN was formed in 1998 as a nonprofit public benefit corporation with a community of participants from all over the world.

	- <https://www.icann.org/>
	- <https://lookup.icann.org/>

??? info "IANA"

	Internet Assigned Numbers Authority

	> The global coordination of the DNS Root, IP addressing, and other Internet protocol resources is performed as the Internet Assigned Numbers Authority (IANA) functions.

	- <https://www.iana.org/>
	- [DNS response codes](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml)

??? info "ARIN"

	American Registry for Internet Numbers.

	> Established in December 1997, the American Registry for Internet Numbers (ARIN) is a nonprofit, member-based organization that supports the operation and growth of the Internet.
	>
	> ARIN accomplishes this by carrying out its core service, which is the management and distribution of Internet number resources such as Internet Protocol (IP) addresses and Autonomous System Numbers (ASNs). ARIN manages these resources within its service region, which is comprised of Canada, the United States, and many Caribbean and North Atlantic islands. ARIN also coordinates policy development by the community and advances the Internet through informational outreach.

	You can perform WHOIS lookups and obtain ownership information on network ranges and addresses through ARIN.

	- <https://www.arin.net/>

??? info "MDN (Mozilla Developer Network) Documentation"

	This is an essential resource for anything web standards (or web code) related.

	> MDN Web Docs is an open-source, collaborative project that documents web platform technologies, including CSS, HTML, JavaScript, and Web APIs. We also provide extensive 🧑‍🎓 learning resources for beginning developers and students.

	- <https://github.com/mdn>
	- [Web Specification Docs](https://github.com/mdn/content/)

??? info "W3C (World Wide Web Consortium)"

	> An international community that develops open standards to ensure the long-term growth of the Web.

	- <https://github.com/w3c>
	- <https://w3c.github.io/html-reference/>

??? info "Usb Specifications & Documentation"

	usb.org details everything about the USB specification. This is useful for example if you're [observing USB communications with Wireshark](https://wiki.wireshark.org/CaptureSetup/USB) or [building rules for USBGuard](https://usbguard.github.io/documentation/rule-language.html).

	- <https://usb.org/>
	- <https://www.usb.org/defined-class-codes>


??? info "FCCID"

	FCC documentation and searchable databases.

	- <https://www.fcc.gov/oet/ea/fccid>
	- <https://fccid.io>


## :material-security: Information Security


### :material-dns: DNS

??? info "Cloudflare 1.1.1.1"

	> 1.1.1.1 offers an encrypted service through DNS over HTTPS (DoH) or DNS over TLS (DoT) for increased security and privacy.

	- <https://developers.cloudflare.com/dns/>
	- <https://developers.cloudflare.com/1.1.1.1/>

	To see if you're on 1.1.1.1, go to <https://one.one.one.one/help/>

??? info "Quad9 9.9.9.9"

	> Quad9 is a free service that replaces your default ISP or enterprise Domain Name Server (DNS) configuration.

	Features include DNS over TLS, HTTPS, DNSSEC, threat blocking, and more.

	- <https://quad9.net/>

	To see if you're on Quad9, to to <https://on.quad9.net/>.

??? info "NextDNS"

	NextDNS is essentially a web-based solution to give you full visibility and control over your DNS usage. There are both free and paid plans.

	- <https://nextdns.io/>

	To see if you're on NextDNS, go to <https://test.nextdns.io/>.

??? info "DNS4EU"

	> Supported by the European Union Agency for Cybersecurity (ENISA), the European Union's DNS4EU secure-infrastructure project provides a protective, privacy-compliant, and resilient DNS service to strengthen digital sovereignty and security for EU citizens, governments, and critical infrastructure.

	Discovered on the [SANS ISC Stormcast from Tuesday, June 10th, 2025](https://isc.sans.edu/podcastdetail/9486).

	- <https://www.joindns4.eu/>
	- [Resolver Configuration Information](https://www.joindns4.eu/for-public#resolver-options)

	Currently there's no browser-based diagnostic endpoint dedicated to verifying you're using their resolvers like Cloudflare or Quad9 have.

??? example "Trickest Resolvers"

	> The most exhaustive list of reliable DNS resolvers

	- <https://github.com/trickest/resolvers>

### :material-clock-time-four-outline: NTP

!!! info "Network Time Security"

    This is the DNS over TLS/HTTPS of NTP. It's not encrypted, but packets integrity is guaranteed with signing.

    [It's described in RFC 8915](https://blog.cloudflare.com/nts-is-now-rfc/) and many NTP daemons support it.

??? info "OS Time Services and Pools"

	Many projects and OS's have common pools they use, or even their own.

	- `ntp.ubuntu.com`

??? info "Google's Time Service"

	[`time.google.com`](https://developers.google.com/time)

??? info "Cloudflare's Time Service"

	[`time.cloudflare.com`](https://developers.cloudflare.com/time-services/ntp/usage/)

## :material-sword-cross: Offense

### :material-text-box-search: Methodology & Resources

!!! abstract "PTES (Penetration Testing Execution Standard)"

	The PTES is a standard first drafted in 2009. It's designed to provide both businesses and security service providers with a common language and scope for performing penetration testing. It's been referenced in a number of training courses and by those who helped create it over the years. [The FAQ provides additonal overview](https://github.com/OpenSBK/ptes/blob/main/faq.md).

	Kevin Johnson (SecureIdeas, OpenSBK) was on [Paul's Security Weekly #785](https://securityweekly.com/psw-785) to talk about this updated version of the PTES, now on GitHub for others to contribute to. It was mentioned again in [SWN-453](https://securityweekly.com/swn-453), where one of OpenSBK's goals in addition to updating the PTES will be defining the language used in InfoSec.

	- OpenSBK's PTES: <https://github.com/OpenSBK/ptes>
	- Original Site: <http://www.pentest-standard.org/index.php>
	- Original Site (Wayback Machine): <https://web.archive.org/web/20211220050516/http://www.pentest-standard.org/index.php/Main_Page>

!!! quote "Unified Entity Context"

	[Unified Entity Context: The AI Stack Everyone is Building Without Realizing It](https://www.youtube.com/watch?v=IHUqk90ch7I)

	This was discussed as one piece of another episode of Unsupervised Learning by Daniel Miessler. The gist of the episode is AI with a complete context of information, which includes accuracy, understanding of stale or historical information, having access to current information, organizational goals, and more, leads to a world where decision making and understanding isn't splintered and siloed by front ends, platforms, or databases. It's effectively central to an organization with RBAC handled through identity. While all data "lives" in a central location, this removal of silos and handling of access maintains security while improving decision making and understanding by those interacting with the data.

	The highlight though is **the approach to a security assessment** that was discussed.

	Ask these questions to each "layer" of an organization, starting with the C-suite:

	- What is the core function of the business?
	- What are the company's goals?
	- Where is input and output data flowing?

	Use the answers to build a visual map, to illustrate what the company really looks like:

	- Data flow and storage
	- Vendors
	- Who is accessing what
	- What should and should not be in this map

	This creates the context or foundation for you to begin any assessment by revealing areas to focus on you would otherwise not know about without this context.

!!! warning "HoneyPoC: Safely Sourcing Exploits"

    **What happened:** After SIGRed (CVE-2020-1350) was published, [ZephrFish](https://github.com/ZephrFish) posted a fake proof-of-concept to GitHub. Its binaries pinged canary tokens and rickrolled the user. The repo was later renamed [**`CVE-2020-1350_HoneyPoC`**](https://github.com/ZephrFish/CVE-2020-1350_HoneyPoC).

    **Why it matters for PHP2Shell (CVE-2026-109618/109619):** Most public proof-of-concepts are non-functional, mistargeted, AI-generated, cloned, or malicious. Within the first week, a flood of exploit *attempts* have been logged, but it seems only research groups have a functioning exploit. Due to the nature of the bug, it does not look like it can be used at scale. Each target likely needs adjustments for the exploit to succeed. This could change over time, but that's how this started.

	HoneyPoC's payload was a harmless canary, but a real threat actor would have swapped in an implant.

    **Rules:**

    - Read it before you run it, including dependencies. If you can't read it, don't run it.
    - Precompiled binaries with no source to rebuild them yourself, is suspicious.
    - Treat unvetted proof of concept code as malware.
    - Patch regardless. Patching doesn't depend on a PoC existing.

??? abstract "HackTricks"

	HackTricks is one of the largest resources of hacking knowledge. The original author also created [PEASS](https://github.com/peass-ng/PEASS-ng).

	- <https://book.hacktricks.wiki/>
	- <https://github.com/HackTricks-wiki/hacktricks>

??? abstract "SecLists"

	- <https://github.com/danielmiessler/SecLists>

??? abstract "Statistically Likely Usernames"

	- <https://github.com/insidetrust/statistically-likely-usernames>

??? abstract "Trickest Wordlists_"

	- <https://github.com/trickest/wordlists>

### :material-target: Bug Bounties

!!! abstract "R-s0n Framework"

	> Bug Bounty Hunting Framework Designed to Help Beginners Compete w/ the Pros.

	- <https://github.com/R-s0n>
	- <https://github.com/R-s0n/ars0n-framework-v2>
	- [Full Bug Bounty Recon Methodology Using My Bug Bounty Hunting Framework | Beta Launch @ DEFCON 33](https://www.youtube.com/watch?v=Kw1tPiVxBTg)
	- [DEFCON 32 Bug Bounty Village Workshop Resources](https://github.com/R-s0n/bug-bounty-village-defcon32-workshop)

??? bug "HackerOne"

	- <https://www.hackerone.com/>

??? bug "Bugcrowd"

	- <https://www.bugcrowd.com/>


### :material-network: Network

This includes general network information as well as network-focused tools.

??? question "nmap"

	Perhaps the most well known network scanner available.

	- <https://nmap.org/>

??? question "naabu"

	> A fast port scanner written in go with a focus on reliability and simplicity. Designed to be used in combination with other tools for attack surface discovery in bug bounties and pentests

	naabu's release binaries are statically compiled. This is incredibly useful if you're struggling to get a statically compiled `nmap` to run on a machine.

	- <https://github.com/projectdiscovery/naabu>

??? question "masscan"

	> TCP port scanner, spews SYN packets asynchronously, scanning entire Internet in under 5 minutes.

	- <https://github.com/robertdavidgraham/masscan>

??? question "SSH-Snake"

	> SSH-Snake is a self-propagating, self-replicating, file-less script that automates the post-exploitation task of SSH private key and host discovery.

	- <https://github.com/MegaManSec/SSH-Snake>

??? success "gs-netcat (gsocket)"

	> Allows two machines on different networks to communicate with each other
	>
	> Abandon the thought of IP Addresses and Port Numbers. Instead start thinking that two programs should be able to communicate with each other as long as they know the same secret (rather than each other's IP Address and Port Number). The Global Socket library facilitates this: It locally derives temporary session keys and IDs and connects two programs through the Global Socket Relay Network (GSRN) regardless and independent of the local IP Address or geographical location.
	>
	> Once connected the library then negotiates a secure TLS connection(End-2-End). The secret never leaves your workstation. The GSRN sees only the encrypted traffic.
	>
	> The GSRN is a free cloud service and is free to use by anyone.

	- <https://www.kali.org/tools/gsocket/#gs-netcat>


### :material-application-brackets: Web Application

!!! abstract ":simple-owasp: OWASP Top 10"

	> The OWASP Top 10 is a standard awareness document for developers and web application security. It represents a broad consensus about the most critical security risks to web applications.
	>
	> Globally recognized by developers as the first step towards more secure coding.
	>
	> Companies should adopt this document and start the process of ensuring that their web applications minimize these risks. Using the OWASP Top 10 is perhaps the most effective first step towards changing the software development culture within your organization into one that produces more secure code.

	- <https://owasp.org/www-project-top-ten/>
	- <https://github.com/OWASP/www-project-top-ten/blob/master/index.md>

!!! abstract ":simple-owasp: OWASP Web Security Testing Guides"

	>  The Web Security Testing Guide is a comprehensive Open Source guide to testing the security of web applications and web services.

	- <https://github.com/OWASP/wstg>
	- [WSTG Table of Contents](https://github.com/OWASP/wstg/tree/master/document)
	- [WSTG Checklists](https://github.com/OWASP/wstg/tree/master/checklists)
	- [OWASP Cheat Sheets](https://github.com/OWASP/CheatSheetSeries/tree/master/cheatsheets)

??? abstract "PayloadsAllTheThings"

	A collection of payloads and techniques for application security / web application pentesting.

	- <https://swisskyrepo.github.io/PayloadsAllTheThings/>
	- <https://github.com/swisskyrepo/PayloadsAllTheThings>

??? example ":simple-burpsuite: Burpsuite"

	Web application security testing tool, has free and paid licenses.

	- <https://portswigger.net/burp>

??? danger ":simple-zap: ZAProxy"

	Open source and free alternative to Burpsuite maintained by OWASP.

	- <https://github.com/zaproxy/>


	```bash
	# Install in Kali
	sudo apt install -y zaproxy
	```

??? bug "Caido"

	A new web application pentesting tool, similar to Burpsuite, has free and paid plans.

	- <https://caido.io/>
	- <https://github.com/caido>

??? danger "JS-TAP"

	> JavaScript payload and supporting software to be used as XSS payload or post exploitation implant to monitor users as they use the targeted application. Also includes a C2 for executing custom JavaScript payloads in clients, and a "mimic" feature that automatically generates custom payloads.

	Trap Mode uses the [iframe trap technique](https://trustedsec.com/blog/persisting-xss-with-iframe-traps). Implant mode means you've embedded JS-TAP into a javascript file on the server after gaining access to the server.

	- <https://github.com/hoodoer/JS-Tap>
	- <https://trustedsec.com/blog/js-tap-weaponizing-javascript-for-red-teams>

??? quote "SquareX: Polymorphic Extensions"

	Researchers demonstrate malicious browser extensions can effectively mimic and disable other browser extensions without really notifiying the user. The example in the demo video shows a proof-of-concept tool mimicking the user's password manager browser extension.

	Discovered on [Security Weekly News #457](https://securityweekly.com/swn-457).

	- <https://sqrx.com/polymorphic-extensions>


### :simple-linux: Linux & Unix-like

??? info "linPEAS (PEASS-ng)"

	- [linPEAS](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS)
	- [PEASS-ng/parsers](https://github.com/peass-ng/PEASS-ng/tree/master/parsers)
	- <https://github.com/peass-ng/PEASS-ng>
	- <https://gitlab.com/kalilinux/packages/peass-ng/>

	Basic usage:

	```bash
	cd ~/Downloads
	wget 'https://gitlab.com/kalilinux/packages/peass-ng/-/raw/kali/master/linpeas.sh'
	bash ./linpeas.sh | tee ~/linpeas.log.1
	```

	For targeted reviews:

	```bash
	targeted_checks='system_information
	container
	cloud
	procs_crons_timers_srvcs_sockets
	network_information
	users_information
	software_information
	interesting_files
	api_keys_regex'

	for check in targeted_checks
	do
		bash ./linpeas.sh -q -N -o "$check" | tee "$HOME/linpeas_$check_$(date +%FT%T).log"
	done
	```

	For system hardening reports and diffs over time:

	```bash
	# Generate JSON and HTML log files
	mkdir ~/src && cd ~/src
	git clone https://github.com/peass-ng/PEASS-ng.git
	cd PEASS-ng/parsers
	python3 ./peas2json.py ~/Documents/linpeas.log.1 ~/Documents/linpeas.log.json
	python3 ./json2html.py ~/Documents/linpeas.log.json ~/Documents/linpeas.log.html
	```

??? danger "GTFOBins"

	> GTFOBins is a curated list of Unix binaries that can be used to bypass local security restrictions in misconfigured systems.

	- <https://gtfobins.github.io/>

??? danger "LOLESXi"

	> LOLESXi features a comprehensive list of binaries/scripts natively available in VMware ESXi that adversaries have utilised in their operations. The information on this site is compiled from open-source threat research.

	- <https://github.com/LOLESXi-Project/LOLESXi>

??? bug "Curing"

	> Curing is a POC of a rootkit that uses io_uring to perform different tasks without using any syscalls.

	Discovered on [Schneier's blog](https://www.schneier.com/blog/archives/2025/04/new-linux-rootkit.html).

	- <https://github.com/armosec/curing>

??? bug "Loony Tunables"

	A buffer overflow in the `GLIBC_TUNABLES` environment variable allows local attackers to write and execute a file as SUID root.

	- [CVE-2023-4911](https://nvd.nist.gov/vuln/detail/CVE-2023-4911)
	- [IppSec video demo with shellcode debugging](https://www.youtube.com/watch?v=1iV-CD9Apn8)
	- [Qualys Disclosure](https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so)
	- [X: bl4sty Python3 PoC (from the IppSec Video)](https://twitter.com/bl4sty/status/1710634253518582047)
	- [PoC mirror'd on GitHub, with comments](https://github.com/KernelKrise/CVE-2023-4911/tree/0ad0ba9a91a209089d8c4e714e18beca8c9e43e5)

	*Everything below was learned from the Qualys disclosure and the IppSec video.*

	**Fix**

	Update glibc to the latest version with apt.

	**Detection**

	Failed `su` authentication attempts in kern.log and auth.log.

	To check if a box is vulnerable:
	```bash
	$ env -i "GLIBC_TUNABLES=glibc.malloc.mxfast=glibc.malloc.mxfast=A" "Z=`printf '%08192x' 1`" /usr/bin/su --help
	# If segfault, then vulnerable
	# If /bin/su help prints, then not vulnerable
	```

	**Customizing the Exploit**

	If you want to write your own shellcode, you can do so using pwntools:

	```bash
	apt-get install python3 python3-pip python3-dev git libssl-dev libffi-dev build-essential
	python3 -m pip install --upgrade pwntools
	```

	Open a python shell:

	```python
	from pwn import *

	# Craft the /bin/sh suid call, this gets embedded into libc.so.6
	context.arch = 'amd64'; asm(shellcraft.setuid(0) + shellcraft.setgid(0) + shellcraft.sh()).hex()

	# Craft the exit code (it will match the original)
	asm(shellcraft.exit(0x66)).hex()
	```

	**Backporting the Exploit**

	TO DO: On some (older) systems the PoC will print the actual `--help` output for "su" even if libc6 is vulnerable. It will also create a folder called `''$'\b'` instead of the folder `"`. This needs fixed.

??? bug "Copy Fail"

	> Most Linux LPEs need a race window or a kernel-specific offset.
	> Copy Fail is a straight-line logic flaw - it needs neither.
	> The same 732-byte Python script roots every Linux distribution shipped since 2017.
	>
	> One logic bug in authencesn, chained through AF_ALG and splice() into a 4-byte page-cache write - silently exploitable for nearly a decade.

	- [copy_fail_exp.py](https://github.com/theori-io/copy-fail-CVE-2026-31431/blob/main/copy_fail_exp.py)
	- [copy.fail](https://copy.fail/#copy-fail)
	- [CVE-2026-31431](https://nvd.nist.gov/vuln/detail/CVE-2026-31431)

	**Fix**

	Update to the latest kernel.


### :material-microsoft-windows: Windows

**Enumeration**

??? info "winPEAS (PEASS-ng)"

	- [winPEAS](https://github.com/peass-ng/PEASS-ng/tree/master/winPEAS)
	- [PEASS-ng/parsers](https://github.com/peass-ng/PEASS-ng/tree/master/parsers)
	- <https://github.com/peass-ng/PEASS-ng>
	- <https://gitlab.com/kalilinux/packages/peass-ng/>

??? info "HostRecon"

	- <https://github.com/dafthack/HostRecon>

??? info "Seatbelt"

	- <https://github.com/GhostPack/Seatbelt>

??? info "PrivescCheck"

	- <https://github.com/itm4n/PrivescCheck>

**Execution & PrivEsc**

??? danger "PowerSploit"

	- <https://github.com/PowerShellMafia/PowerSploit>

??? danger "LOLBAS"

	> Living Off The Land Binaries, Scripts and Libraries

	- <https://lolbas-project.github.io/#>

??? danger "LOLDrivers"

	> An extensive and well-organized collection of vulnerable and malicious Windows drivers.

	- <https://github.com/magicsword-io/LOLDrivers>
	- <https://www.loldrivers.io/>

??? danger "HijackLibs"

	> This project aims to keep a record of publicly disclosed DLL Hijacking opportunities.
	>
	> You can find the web version of this repository on https://www.hijacklibs.net.

	- <https://github.com/wietze/HijackLibs>

??? bug "UACME"

	- <https://github.com/hfiref0x/UACME>

??? bug "PrintSpoofer"

	- <https://github.com/itm4n/PrintSpoofer>

??? abstract "WinPwn"

	- <https://github.com/S3cur3Th1sSh1t/WinPwn>
	- <https://github.com/S3cur3Th1sSh1t/Creds>

??? danger "Bolthole"

	> A proof-of-concept ClickOnce payload for Red Teams to establish initial access in authorized penetration tests.

	- <https://github.com/rvrsh3ll/Bolthole>
	- [Exploring ClickOnce and .NET Hijacking for SSH Initial Access](https://www.youtube.com/watch?v=Zid7tB0Iyss)

	This is another BHIS tool presentation, this time by Steve Borosh. To try and summarize:

	- Use Azure WebApps to deliver the payload through a ClickOnce dialogue, on a "trusted" domain
	- This is the same style of prompt you get when opening application links in the browser
	- Effectiveness depends on the ruse / social engineering / circumstance
	- The app is a signed ssh / sshd package in .NET
	- It's designed and embedded with the key material to connect back to your own server
	- The connection does not allow command execution
	- The connecting user has no shell `sudo useradd -m -s /usr/sbin/nologin clientnameuser`
	- The attacker gains a full SOCKS proxy through the endpoint
	- This may not look entirely malicious to some tools

	How to detect this:

	- Look at networked processes on endpoints
	- Inspecting protocols on ALL ports
	- Inspecting code signatures on binaries
	- Preventing execution of unauthorized applications

??? bug "RedSun"

	- <https://github.com/Nightmare-Eclipse/RedSun>

??? bug "BlueHammer"

	> Insufficient granularity of access control in Microsoft Defender allows an authorized attacker to elevate privileges locally.

	- [CVE-2026-33825](https://nvd.nist.gov/vuln/detail/CVE-2026-33825)
	- <https://github.com/Nightmare-Eclipse/BlueHammer>

??? danger "ConPtyShell"

	> ConPtyShell is a Fully Interactive Reverse Shell for Windows systems.
	>
	> The introduction of the Pseudo Console (ConPty) in Windows has improved so much the way Windows handles terminals. ConPtyShell uses this feature to literally transform your bash in a remote powershell.

	It makes reverse shells in Windows much less brittle.

	- <https://github.com/antonioCoco/ConPtyShell>

**Evasion**

??? danger "CarbonCopy"

	> A tool which creates a spoofed certificate of any online website and signs an Executable for AV Evasion. Works for both Windows and Linux.

	- <https://github.com/paranoidninja/CarbonCopy>

	*Mentioned in Discord at [42:57 of Exploring ClickOnce and .NET Hijacking for SSH Initial Access](https://www.youtube.com/watch?v=Zid7tB0Iyss).*

??? danger "SigThief"

	> Stealing Signatures and Making One Invalid Signature at a Time.

	- <https://github.com/secretsquirrel/SigThief>

	*Mentioned in Discord at [42:57 of Exploring ClickOnce and .NET Hijacking for SSH Initial Access](https://www.youtube.com/watch?v=Zid7tB0Iyss).*

??? danger "LazySign"

	> Create fake certs for binaries using windows binaries and the power of bat files.

	- <https://github.com/jfmaes/LazySign>

	*Mentioned in Discord at [42:57 of Exploring ClickOnce and .NET Hijacking for SSH Initial Access](https://www.youtube.com/watch?v=Zid7tB0Iyss).*

??? danger "Limelighter"

	> A tool which creates a spoof code signing certificates and sign binaries and DLL files to help evade EDR products and avoid MSS and sock scruitney. LimeLighter can also use valid code signing certificates to sign files. Limelighter can use a fully qualified domain name such as `acme.com`.

	- <https://github.com/Tylous/Limelighter>

	*Mentioned in Discord at [42:57 of Exploring ClickOnce and .NET Hijacking for SSH Initial Access](https://www.youtube.com/watch?v=Zid7tB0Iyss).*

??? danger "Bypassing Windows Defender Application Control (WDAC) with Loki C2"

	> ...because I replaced the Teams /resources/app/ directory with Loki C2 Agent's code, the Electron-based Teams application now executes Loki C2 Agent's JavaScript inside the trusted Teams process.

	- <https://securityintelligence.com/x-force/bypassing-windows-defender-application-control-loki-c2/>

	Additional resources from the article:

	- [Microsoft: Applications that can Bypass WDAC and How to Block Them](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/applications-that-can-bypass-appcontrol)
	- [T1218.015: System Binary Proxy Execution: Electron Applications](https://attack.mitre.org/techniques/T1218/015/)
	- <https://github.com/mttaggart/quasar>
	- <https://taggart-tech.com/quasar-electron/>

	To try and summarize this:

	- WDAC is a security boundary to prevent executing untrusted software
	- [LOLBAS](https://lolbas-project.github.io/) details these kinds of bypasses
	- Electron applications are interesting targets
		- They're the reverse of EXE / DLL's in that the Electron EXE exposes API's to .js files and .node modules
		- Goal is to execute arbitrary JS and leverage existing Node modules through a trusted Electron application
		- Electron apps can enforce integrity checking on JS scripts they execute which can help mitigate this vector
	- Node modules have limitations, but can be stealthier
		- Largely undocumented internal structures
		- If you use a function of a signed Node module instead of PowerShell, you avoid spawning processes and being caught
		- Execute everything in JS to remain stealthier
	- The post uses the legacy version of Teams to achieve code execution and C2 deployment via JS

??? danger "SharpKiller"

	- <https://github.com/S1lkys/SharpKiller>

??? danger "Amsi-Killer"

	- <https://github.com/ZeroMemoryEx/Amsi-Killer>

??? danger "Invoke-SharpLoader"

	- <https://github.com/S3cur3Th1sSh1t/Invoke-SharpLoader>

??? danger "KillDefender"

	- <https://github.com/pwn1sher/KillDefender>

??? danger "EDRSandblast"

	- <https://github.com/wavestone-cdt/EDRSandblast>

??? danger "PPLdump"

	- <https://github.com/itm4n/PPLdump>

??? danger "PPLGuard"

	- <https://github.com/elastic/PPLGuard>

??? tip "Invoke-Obfuscation"

	> Invoke-Obfuscation is a PowerShell v2.0+ compatible PowerShell command and script obfuscator.

	- <https://github.com/danielbohannon/Invoke-Obfuscation>
	- <https://github.com/danielbohannon/Revoke-Obfuscation>
	- <https://github.com/danielbohannon/Invoke-CradleCrafter>
	- <https://github.com/danielbohannon/Invoke-DOSfuscation>

**Data Harvesting & Exfiltration**

??? tip "pypykatz"

	pypykatz allows you to work with Windows data dumps locally on Linux.

	- <https://github.com/skelsec/pypykatz>

??? tip "mimikatz"

	- <https://github.com/gentilkiwi/mimikatz>

??? info "Invoke-Mimikatz"

	- <https://github.com/PowerShellMafia/PowerSploit/blob/master/Exfiltration/Invoke-Mimikatz.ps1>

??? tip "LetMeowIn"

	> A sophisticated, covert LSASS dumper using C++ and MASM x64.

	- <https://github.com/Meowmycks/LetMeowIn>

??? bug "YellowKey"

	Bypass BitLocker on Windows 11. Requires physical access + a USB drive.

	- <https://github.com/Nightmare-Eclipse/YellowKey>
	- [Schneier: Zero-Day Exploit Against Windows BitLocker](https://www.schneier.com/blog/archives/2026/05/zero-day-exploit-against-windows-bitlocker.html)

### :simple-apple: macOS

??? info "macPEAS (PEASS-ng)"

	- [linPEAS](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS)
	- [PEASS-ng/parsers](https://github.com/peass-ng/PEASS-ng/tree/master/parsers)
	- <https://github.com/peass-ng/PEASS-ng>
	- <https://gitlab.com/kalilinux/packages/peass-ng/>


### :material-microsoft-windows: Active Directory

??? info "adsecurity.org"

	One of the most robust resources to Active Directory security, hardening, pentesting, and information in general.

	- <https://adsecurity.org/>

??? abstract "InternalAllTheThings"

	> Active Directory and internal pentest cheatsheets.

	- <https://swisskyrepo.github.io/InternalAllTheThings/>
	- <https://github.com/swisskyrepo/InternalAllTheThings>

??? danger "SharpLAPS"

	> Retrieve LAPS password from LDAP.

	- <https://github.com/swisskyrepo/SharpLAPS>

??? bug "KrbRelayUp"

	> A no-fix local privesc to SYSTEM on AD joined machines where LDAP signing is not enforced

	Manually executing this attack combines PowerMad/SharpMad + KrbRelay + Rubeus + SCMUACBypass. This tool wraps all of those tools together.

	- <https://github.com/Dec0ne/KrbRelayUp>


### :material-wifi: Wireless

!!! abstract "WiFi Challenge Lab Walkthrough"

	Think of this as "WirelessAllTheThings". This walkthrough will demonstrate a number of WiFi attacks, from recon and basic commands to operate wireless tools on Linux, to attacking OPN, WEP, WPA/2/3 and MGT enterprise networks.

	*The latest information is available in the [CWP Course](https://academy.wifichallenge.com/courses/certified-wifichallenge-professional-cwp)*.

	- <https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/>
	- [wpa_supplicant Configuration Templates](https://r4ulcl.com/posts/top-10-wi-fi-hacking-tips/#7-connect-to-ap-using-cli-instead-of-network-manager)
	- [Attack Paths Based on Network Type](https://r4ulcl.com/posts/top-10-wi-fi-hacking-tips/#10-always-keep-in-mind-the-basic-attack-paths-for-each-network)

!!! abstract "eaphammer Wiki"

	eaphammer is one of the most versatile wireless pentesting tools available, with capabilities for targeting enterprise (WPA-MGT) networks, hosting rogue APs with captive portals and more.

	The Wiki contains a ton of useful information for wireless pentesting methods and tools.

	- [eaphammer Wiki](https://github.com/s0lst1c3/eaphammer/wiki)

!!! abstract "Pi-PwnBox Rogue-AP Wiki"

	The project itself focuses on being a guide for building and managing a homemade (headless) PwnBox / RogueAP based on Raspberry Pi & Alfa WiFi USB Adapters.

	The Wiki contains a ton of useful information for wireless pentesting methods and tools. This includes methodology, tool commands, and a Mind Map that can help you work out the plan of attack based on any situation.

	- [Pi-PwnBox Rogue-AP Wiki](https://github.com/koutto/pi-pwnbox-rogueap/wiki)
	- [WPA Protocol Overview](https://github.com/koutto/pi-pwnbox-rogueap/wiki/04.-WPA-Protocol-Overview)

??? abstract "WiGLE"

	> All the networks. Found by Everyone.

	- <https://wigle.net/>

	You can upload your own capture data to contribute. You'll need to create an account to do so.

	> The WiGLE database is composed entirely of observations contributed by users like you.
	>
	> We currently support DStumbler, G-Mon, inSSIDer, Kismac, Kismet, MacStumbler, NetStumbler, Pocket Warrior, Wardrive-Android, WiFiFoFum, WiFi-Where, WiGLE WiFi Wardriving, and Apple consolidated DB formats. Click the button for our upload tool, as well as a detailed list of files formats by tool.

	What's incredibly useful is the ability to download CSV's of the most statistically common SSIDs, BT / BLE devices, as well as seeing historical stats in general. You'll note that [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) does not have a wordlist of common SSID's. If you're left guessing SSID strings when attempting to decloak an AP via bruteforce with [mdk4](https://github.com/aircrack-ng/mdk4), this is your best option. This assumes you could not find any historical WiGLE or similar public data / hints on the target. Either use this list to construct a custom wordlist based on other in-scope targets, or simply try this wordlist as a last resort.

	- <https://wigle.net/stats#>
	- <https://wigle.net/csv/ssid.csv>
	- <https://wigle.net/csv/bt-name.csv>
	- <https://wigle.net/csv/ble-name.csv>

**Wi-Fi**

??? danger "aircrack-ng"

	> WiFi security auditing tools suite.

	- <https://github.com/aircrack-ng/aircrack-ng>

	**Installation**

	Best installation methods:

	- Via pentest distribution package repositories, for other distros, see repo versions available [here](https://github.com/aircrack-ng/aircrack-ng#repository-versions) and confirm your arch is supported
	- If not on Kali, and you're on a Raspberry Pi, you'll likely need to [build from source](https://github.com/aircrack-ng/aircrack-ng#building)

	**Usage**

	This is just a quick overview, the commands are too numerous to include here. Generally though, many of the aircrack-ng tools, especially `aireplay-ng` use the pattern `[command] [type] [ap] [client] [interface]`.

	- `airmon-ng` Configure wireless cards
	- `airodump-ng` Observe and record wireless activity, including auth packets
	- `aireplay-ng` Used to execute most of the common attacks on WiFi, otherwise use `mdk4`
	- `aircrack-ng` CPU-based cracking, easy to run on capture files (pcap / cap)

	airmon-ng

	```bash
	sudo airmon-ng check kill
	sudo airmon-ng start wlan0 [channel]
	sudo airmon-ng stop wlan0mon
	```

	airodump-ng (each time you `-w` a new capture file with the same name, it appends a number to it for you)

	```bash
	# Capture everything, automatically hops between all channels on 2.4GHz and 5GHz
	sudo airodump-ng --manufacturer --wps --band abg -w wlan0-triage wlan0mon

	# Focus on a single channel + AP, this is necessary for collecting relevant data
	sudo airodump-ng --manufacturer --wps -c 11 -d '<bssid>' -w c11_<bssid> wlan0mon
	```

??? danger "mdk4"

	> MDK is a proof-of-concept tool to exploit common IEEE 802.11 protocol weaknesses.

	- <https://github.com/aircrack-ng/mdk4>

	`mdk4` is very fast, 350 tries/second in most cases, but will only print the line in the wordlist that it's working on, every few seconds. This will make it appear as though it's only trying 1 word every few seconds, which is not actually the case. You can verify this by following the full data stream in Wireshark on the same interface running mdk4.

	`mdk4` also only tries lines from the wordlist that match the ESSID length.

	```bash
	# You must be on the same channel as the target
	sudo airmon-ng start wlan3 11  # Sets wlan3mon to channel 11

	# Run mdk4 against the hidden network's BSSID, using a -f wordlist.txt
	sudo mdk4 wlan3mon p -t "${BSSID}" -f ./essid_list.txt

	# You'll see the following result if successful:
	<SNIP>
	Probe Response from target AP with SSID <SSID-NAME>
	Job's done, have a nice day :)
	```

??? danger "Bettercap"

	> The Swiss Army knife for 802.11, BLE, HID, CAN-bus, IPv4 and IPv6 networks reconnaissance and MITM attacks.

	- <https://github.com/bettercap/bettercap/releases>
	- [Installation](https://www.bettercap.org/project/installation/)
	- [Usage](https://www.bettercap.org/usage/interactive_session/) (The module examples show some great recon one-line commands using `ticker`)

	**New Wireless Stack**

	Bettercap [appears to use the same method as wifit3](https://github.com/bettercap/bettercap/commit/12a949c12024a95e20849f3f40f8d69dd29275ff) to bypass the OS wireless stack for fewer kernel driver dependencies.

	---

	**Remote Usage & Deployment**

	Bettercap has precompiled release files for macOS, Linux, and Windows. It's also very easy to build from source which is necessary on Raspberry Pi if you aren't running Kali Linux. There's both, web and CLI interfaces to use which are rich and easy to navigate.

	See [linux-configs/ubuntu/install-rf-tools.sh]() for the setup steps in bash.

	:lucide-list-todo: TODO: Ansible role to build this.

	- Raspberry Pi 5 + NVME HAT
	- [Install `bettercap` as a systemd service](https://github.com/bettercap/bettercap/blob/master/bettercap.service), to launch the web UI on boot
	- Tailscale for remote access
	- Control the bettercap node from a browser, SSH, or your phone

??? danger "wifit2"

	Targets and automates WiFi attacks against non-MGT networks. Can also de-cloak targets, a good point of reference on how to execute these attacks.

	> Wifite is designed to use all known methods for retrieving the password of a wireless access point (router). These methods include:
	>
	>     - WPS: The Offline Pixie-Dust attack
	>     - WPS: The Online Brute-Force PIN attack
	>     - WPA: The WPA Handshake Capture + offline crack.
	>     - WPA: The PMKID Hash Capture + offline crack.
	>     - WEP: Various known attacks against WEP, including fragmentation, chop-chop, aireplay, etc.
	>
	> Run wifite, select your targets, and Wifite will automatically start trying to capture or crack the password.

	- <https://github.com/derv82/wifite2>

??? danger "wifit3"

	> - Cross-Platform: Runs identically on Linux, macOS, and Windows.
	> - Wireless Driver Heaven: Built-in wireless stack avoids kernel driver versioning hell and Windows' NDIS.
	> - Zero Runtime Dependencies: No aircrack-ng or reaver, just pure Python with PyUSB & Textual libraries.

	- <https://github.com/derv82/wifit3>

??? question "USB-WiFi Guide"

	> The mission of this site is to provide educational information, reviews of USB WiFi adapters and links to specific adapters that are known to perform well with Linux ( see The Plug and Play List ).

	- <https://github.com/morrownr/USB-WiFi>
	- [Recommended Adapters for Kali Linux](https://github.com/morrownr/USB-WiFi/blob/main/home/Recommended_Adapters_for_Kali_Linux.md)

	The cards using the mediatek/mt76 drivers appear to be the most supported as of early 2025.

	When comparing available cards, note the AXML and AXM cards look the same but are different from the ACH and ACM cards in that they also have Bluetooth functionality built-in (which casues issues on Ubuntu in some cases). All 4 use the mediatek/mt76 drivers.

??? example "rtl8812au"

	These kernel drivers are no longer included in Kali by default, and these repos are where you'll need to obtain the source to compile and load them.

	You'll run into this if you use some of the popular ALFA USB cards like the AWUS036ACH, or AWUS036ACS.

	- <https://github.com/aircrack-ng/rtl8812au> (Deprecated)
	- <https://github.com/lwfinger/rtw88> (Current)

??? example "WiFiChallengeLab-docker"

	This is one of the most useful resources to learning nearly all wireless recon and attack paths in a safe and isolated environment. Deployment options include:

	- Pull the VM from Vagrant or GitHub releases
	- Alternatively install and run the entire lab through docker on a VM or host you have

	My preference is to configure a Kali Linux VM as I would to prepare it for wireless testing, and run the lab via docker on top of it. Your VM will have virtual wireless cards added through the 80211_hwsim kernel module. You can use these to interact with the containerized AP's as if they were "real".

	> Docker version of WiFiChallenge Lab with modifications in the challenges and improved stability. Ubuntu virtual machine with virtualized networks and clients to perform WiFi attacks on OPN, WPA2, WPA3 and Enterprise networks.

	- <https://github.com/r4ulcl/WiFiChallengeLab-docker>


??? example "Wifi-Forge"

	Virtual wireless pentesting lab from BHIS.

	> Wi-Fi Forge provides a safe and legal environment for learning WiFi hacking. Based on the open source Mininet-Wifi, this project automatically sets up the networks and tools needed to run a variety of WiFi exploitation labs, removing the need for the overhead and hardware normally required to perform these attacks.

	- <https://github.com/blackhillsinfosec/Wifi-Forge>


??? question "wifi_db"

	A utility from the creator of WiFi-ChallengeLab to pull useful information from capture files. This is a python tool that creates a browseable SQLite DB.

	- <https://github.com/r4ulcl/wifi_db>

??? question "pcapFilter.sh"

	A utility from the creator of WiFi-ChallengeLab to pull useful information from capture files. This is a CLI tool that outputs text by using `tshark` filters.

	- <https://gist.github.com/r4ulcl/f3470f097d1cd21dbc5a238883e79fb2>

**Bluetooth**

??? tip "Chrome's Built-in Bluetooth Scanner"

	Discoverd on [PSW #867](https://securityweekly.com/psw-867).

	Access the interface via: `chrome://bluetooth-internals` to scan for nearby bluetooth devices.

	- This works on most desktop versions of Chrome
	- Does not appear to work on iOS

??? abstract "nRF52840 MDK"

	> An Open-Source, Micro Development Kit for IoT Applications using the nRF52840 SoC

	- <https://github.com/makerdiary/nrf52840-mdk>

	There are number of official places to order one from. The board and docs are fully open and make it easy to audit or inspect.

??? danger "Morpho"

	> BLE focused, multi-protocol wireless red team framework (built on WHAD)

	- <https://github.com/lukeswitz/Morpho>
	- [Hardware Requirements](https://github.com/lukeswitz/Morpho#hardware-support)

	Needs testing and review, but this appears to be a comprehensive attack surface enumeration tool for BLE devices.

	This tool is built on the [WHAD](https://github.com/whad-team/whad-client) framework.

??? info "WHAD"

	> Wireless Hacking Devices Protocol client

	- <https://github.com/whad-team/whad-client>

	WHAD is a client-side python framework used to interact with RF protocols on a capable device (such as the nRF52840 MDK) and firmware (such as Butterfly).

??? info "Butterfly"

	> ButteRFly is a firmware specifically designed to be used with WHAD that provides the following features:
	>
	> - Bluetooth Low Energy connection sniffing, scanning, hijacking and PDU injection
    > - ZigBee sniffing, scanning and packet injection
    > - Nordic Semiconductor's Enhanced ShockBurst protocol sniffing, scanning and packet injection
    > - Logitech Unifying sniffing, scanning and packet injection

	- <https://github.com/whad-team/butterfly>
	- [Hardware and Installation Instructions](https://whad.readthedocs.io/en/stable/device/compat.html#makerdiary-nrf52840-mdk-usb-dongle)

	It's recommended to use an nRF52840 MDK USB Dongle to run Butterfly.

**Cellular**

??? question "Rayhunter"

	> Rust tool to detect cell site simulators on an orbic mobile hotspot.

	- <https://github.com/EFForg/rayhunter>


### :material-cloud-cog-outline: Cloud

??? danger "MSFTRecon"

	> MSFTRecon is a reconnaissance tool designed for red teamers and security professionals to map Microsoft 365 and Azure tenant infrastructure. It performs comprehensive enumeration without requiring authentication, helping identify potential security misconfigurations and attack vectors.

	- <https://github.com/Arcanum-Sec/msftrecon>

??? danger "GraphRunner"

	> GraphRunner is a post-exploitation toolset for interacting with the Microsoft Graph API. It provides various tools for performing reconnaissance, persistence, and pillaging of data from a Microsoft Entra ID (Azure AD) account.
	>
	> It consists of three separate parts:
	>
	> - A PowerShell script where the majority of modules are located
	> - An HTML GUI that can leverage an access token to navigate and pillage a user's account
	> - A simple PHP redirector for harvesting authentication codes during an OAuth flow

	- <https://github.com/dafthack/GraphRunner>

??? example "Cloud S.L.A.W"

	Cloud Security Lab a Week is a free and high-quality cloud security training platform.

	Discovered on [Unsupervised Learning NO. 471 ](https://newsletter.danielmiessler.com/p/ul-471).

	- <https://slaw.securosis.com/>


### :material-power-plug-battery-outline: ICS & OT

!!! abstract "HardwareAllTheThings"

	> Hardware/IOT Pentesting Wiki

	- <https://swisskyrepo.github.io/HardwareAllTheThings/>
	- <https://github.com/swisskyrepo/HardwareAllTheThings>

!!! abstract "Awesome ICS Security"

	> A curated list of resources related to Industrial Control System (ICS) security.

	- <https://github.com/hslatman/awesome-industrial-control-system-security>

??? danger "Labshock"

	> Labshock provides a ready-to-use environment to learn, simulate and test defensive strategies.

	It's free, with limitations, for personal / educational use.

	- <https://github.com/zakharb/labshock>

??? example "SCADA-LTS"

	> Open Source project for Supervisory Control and Data Acquisiton system. It is an Web-based, multi-platform solution to build your own SCADA environment.

	- <https://github.com/SCADA-LTS/Scada-LTS/wiki>

??? example "OpenPLC / Autonomy Logic"

	> Open-source PLC software for industrial automation, education, and research. Built by Autonomy.

	Labshock uses OpenPLC. This project was also suggested by a security engineer as a way to study ICS and OT in a lab.

	- <https://github.com/thiagoralves/OpenPLC_v3>
	- <https://github.com/thiagoralves/OpenPLC_Editor>
	- [Tools demonstrated at DEF CON 26 talk "Hacking PLCs and Causing Havoc on Critical Infrastructures"](https://github.com/thiagoralves/defcon26)

	The DEFCON 26 repo appears to have the tools and configurations you need to spin up a working test instance in OpenPLC. This needs tested.

	It seems these tools are moving to be maintained by the Autonomy-Logic GitHub as time goes on. The original link to <http://www.openplcproject.com/> now points to Autonomy-Logic. These are effectively forks of the projects above.

	> Everything you need to build, deploy, and manage industrial automation projects at any scale.

	- <https://github.com/Autonomy-Logic>
	- <https://github.com/Autonomy-Logic/OpenPLC_v3>
	- <https://github.com/Autonomy-Logic/openplc-editor>


### :material-lan-connect: C2

??? danger "Sliver"

	> Sliver is an open source cross-platform adversary emulation/red team framework, it can be used by organizations of all sizes to perform security testing. Sliver's implants support C2 over Mutual TLS (mTLS), WireGuard, HTTP(S), and DNS and are dynamically compiled with per-binary asymmetric encryption keys.
	>
	> The server and client support MacOS, Windows, and Linux. Implants are supported on MacOS, Windows, and Linux (and possibly every Golang compiler target but we've not tested them all).

	- <https://github.com/BishopFox/sliver>

??? danger "Merlin"

	>  Merlin is a cross-platform post-exploitation HTTP/2 Command & Control server and agent written in golang.

	- <https://github.com/Ne0nd0g/merlin>

??? danger "Mythic"

	> A collaborative, multi-platform, red teaming framework.

	- <https://github.com/its-a-feature/Mythic>

??? danger "TrevorC2"

	> TrevorC2 is a legitimate website (browsable) that tunnels client/server communications for covert command execution. Written by: Dave Kennedy (@HackingDave) Website: <https://www.trustedsec.com>.
	>
	> TrevorC2 is a client/server model for masking command and control through a normally browsable website. Detection becomes much harder as time intervals are different and does not use POST requests for data exfil.

	- <https://github.com/trustedsec/trevorc2>


## :material-security: Defense

### :material-server-security: Security Platforms

!!! abstract "Why Platforms?"

	This sections covers what I would call "Security Platforms". This is intentionally generic, and meant to be a catch-all for the security "things" out there that are not a single-purpose tool, framework, or a solution specific to any system.

	This section may be broken down later, but for now it includes everything from XDR, SIEM, and AppSec solutions to vulnerability scanners and monitoring platforms.

??? example "wazuh"

	wazuh is a fully open source XDR and SIEM. It's very easy to setup and use, supporting deployment on a number of endpoints. Anything it can't deploy an agent on can ship logs to a central log server that can be ingested later by wazuh.

	- <https://wazuh.com/>
	- <https://github.com/wazuh>

	Overview:

	- SIEM / Log analysis
	- EDR
	- File integrity monitoring
	- Vulnerability detection
	- Configuration assessment

	One drawback to wazuh is that the agent is a regular system process and not a kernel-level process. Ideally you would be catching something before it reaches the kernel and evades detection, but this is what some may consider its weakness compared to other XDR solutions.

??? example "Secuity Onion"

	- <https://github.com/Security-Onion-Solutions>

??? danger "Nzyme"

	> CLOSE ACCESS DENIAL.

	- <https://www.nzyme.org/>
	- <https://github.com/nzymedefense/nzyme>
	- <https://github.com/nzymedefense/nzyme/releases>

	Nzyme is a wirless IDS system capable of surveying WiFI and BLE signals, establishing a baseline, trilateration, alerting on anomalies, and more.

	See the dedicated note page detailing setup and usage: [notes/nzyme.md](notes/nzyme.md).

??? danger "AntiHunter"

	> AntiHunter Perimeter Defense Systems - DIGI Node Firmware
	>
	> - Open-source wireless sensor node for perimeter defense and spectrum awareness.
	> - ESP32-S3 with WiFi/BLE scanning, GPS, SD logging, vibration sensing and LoRa mesh networking.
	> - Deploy one node or a distributed network- each scans independently and coordinates over mesh.

	- <https://github.com/lukeswitz/AntiHunter>

	Similar to Nzyme, a wireless IDS system with mesh network integration.

	Suggested and shared by [Th4ntis](https://github.com/Th4ntis).

??? question "runZero"

	runZero is an asset discovery and attack surface management platform designed to work without agents or authentication. There's a [community edition](https://www.runzero.com/platform/community-edition/) with full features available for up to 100 IPs, which is free for personal / lab use.

	Founded by HD Moore (creator of Metasploit), this has come up on the PSW family of shows on various occassions for its ability to accurately fingerprint devices.

	- <https://www.runzero.com/>
	- <https://github.com/runZeroInc>

	---

	**Platform Support**

	runZero supports almost all major platforms and architectures, including Windows, macOS, Linux, BSD, 32/64-bit, and ARM. Using a Raspberry Pi as an "Explorer" node works really well and has a lot of flexibility. The device you deploy the Explorer service to becomes your internal scanning engine. Ensure you have the right network access in place, or the right number of devices to use as Explorers, to fully enumerate your networks.

	- <https://help.runzero.com/docs/installing-an-explorer/>
	- <https://help.runzero.com/docs/installing-explorer-on-raspberry-pi/>

	---

	**Verifying Binaries**

	runZero is able to build dynamic binaries on-demand, but also uses GPG and a custom signing tool to verify them. The documentation below walks through the process of validating any installers obtained from your console, as they are unique to your instance.

	```
	pub   rsa4096/60EBAAE9AEF08C6D 2022-08-07 [SC] [expires: 2029-08-05]
		Key fingerprint = 9B5D AFF7 D433 4929 8A30  39BD 60EB AAE9 AEF0 8C6D
	uid                 [ unknown] runZero Security <security@runzero.com>
	sub   rsa4096/42ABA0ED4DBCD1C5 2022-08-07 [E] [expires: 2029-08-05]
	```

	- <https://help.runzero.com/docs/binary-verification/>

	In summary:

	- Download the GPG public key
	- Download the verifier tool and its detached signature / hash
	- Verify the verifier tool itself using the detached GPG signature and hash
	- Download your Explorer installer
	- Use the verifier tool to validate the Explorer installer binary

	---

	**Wireless Asset Inventory**

	```bash
	# Ubuntu 24.04 server for Raspberry Pi
	sudo apt update
	sudo apt install -y wireless-tools
	```

	If the explorer is a Raspberry Pi, you'll need to use ethernet for networking + the built in card for scanning, or an external (Alfa) card for scanning if you use the built in card for network connectivity.

	The docs aren't clear on this, but you'll notice the inventory doesn't populate if the explorer node doesn't have both, an available wireless card ***and the necessary local utilities***. If you install Ubuntu 24.04 server on the Raspberry Pi for example, you may not have those packages by default despite them being in `main/`.

	Claude suggested checking for the `wireless-tools` package, which similar to the `iw` package is necessary for using the available wireless interface and requires being installed manually. This appears to be what runZero needs, as this populated the wireless data tab on the next scan.

??? question "Nessus"

	Nessus is possibly the most well known vulnerability scanner. Any pentesting course is likely to introduce Nessus as a method of assessing targets via a network scan.

	See my [notes on Nessus](notes/nessus.md).

	- <https://www.tenable.com/products/nessus>

??? question "OpenVAS"

	OpenVAS is the [only remaining open-source fork](https://greenbone.github.io/docs/latest/history.html) of the original Nessus vulnerability scanner before it went closed-source back in 2005.

	> All [release files](https://github.com/greenbone/openvas/releases) are signed with the [Greenbone Community Feed integrity key](https://community.greenbone.net/t/gcf-managing-the-digital-signatures/101). This gpg key can be downloaded at https://www.greenbone.net/GBCommunitySigningKey.asc and the fingerprint is `8AE4 BE42 9B60 A59B 311C  2E73 9823 FAA6 0ED1 E580`.

	- <https://github.com/greenbone/openvas-scanner>
	- <https://greenbone.github.io/docs/latest/>

	OpenVAS is available in Kali as the `gvm` package.

	- <https://greenbone.github.io/docs/latest/22.4/kali/index.html>
	- <https://www.kali.org/blog/configuring-and-tuning-openvas-in-kali-linux/>
	- <https://www.kali.org/tools/gvm/>

??? question "Sandfly Security"

	Sandfly is an agentless Linux EDR and IR platform, doing everything via SSH. Their blog has a number of interesting examples and resources on Linux threat detection.

	- <https://sandflysecurity.com/>
	- <https://sandflysecurity.com/blog>

??? example "ntop"

	- <https://github.com/ntop/ntopng>

??? example "BLUESPAWN"

	- <https://github.com/ION28/BLUESPAWN>

??? example "OpenEDR"

	- <https://github.com/ComodoSecurity/openedr>

??? example "LimaCharlie"

	- <https://limacharlie.io/>

??? example "Objective-See"

	> Objective-See (was founded) to create simple, yet effective macOS security tools. Such tools are always free and now fully open-source.

	- <https://objective-see.org/about.html>
	- <https://github.com/objective-see>


### :material-microsoft-windows: Windows

??? question "audit-inspector (Windows)"

	> Audit Inspector is a binary tool written in Rust for Windows audit configuration and auditing.

	- <https://github.com/blackhillsinfosec/audit-inspector>


### :simple-linux: Linux & Unix-like

??? tip "Lynis"

	> Security auditing tool for Linux, macOS, and UNIX-based systems. Assists with compliance testing (HIPAA/ISO27001/PCI DSS) and system hardening. Agentless, and installation optional.

	- <https://github.com/cisofy/lynis>

	> Some distributions don't provide an up-to-date version. The very latest developments can be obtained via git.

	```bash
	git clone https://github.com/CISOfy/lynis
	cd lynis && git checkout tags/3.1.6  # pin to a release tag
	./lynis audit system
	```

??? tip "Kernel Lockdown Mode"

	You can set the Linux kernel to lockdown mode by enabling Secure Boot, or by setting the mode manually in GRUB.

	- <https://github.com/torvalds/linux/blob/master/security/lockdown/Kconfig>
	- [manpages: kernel_lockdown](https://manpages.ubuntu.com/manpages/hirsute/man7/kernel_lockdown.7.html)

	What this does:

	- Modifications to the kernel at runtime will require a reboot
	- Makes an attacker's job more difficult at gaining kernel level persistence or escaping the hypervisor. (Stops a number of known rootkits)
	- Disabling Secure Boot at the UEFI level requires physical or serial console access for MOK in the firmware during the boot process

	How this can be defeated:

	- If signing scripts and keys are present on the system at the time of compromise
	- Novel attack against the Linux kernel

	How this can be detected:

	- [Monitor and log root command execution with auditd](https://github.com/Neo23x0/auditd) or [Sysmon](https://github.com/Sysinternals/SysmonForLinux)
	- Watch invokation of `/usr/src/linux-headers-$(uname -r)/scripts/sign-file` and `mokutil`
	- If you did not schedule a shutdown or reboot that occured, you may have been compromised.


	Kernel Command Line Parameters (full list)

	- [kernel.org/admin-guide/kernel-parameters (txt)](https://www.kernel.org/doc/html/latest/_sources/admin-guide/kernel-parameters.rst.txt)
	- [kernel.org/admin-guide/kernel-parameters (html)](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)

	>         lockdown=       [SECURITY]
	>                         { none | integrity | confidentiality }
	>                         Enable the kernel lockdown feature. If set to
	>                         integrity, kernel features that allow userland to
	>                         modify the running kernel are disabled. If set to
	>                         confidentiality, kernel features that allow userland
	>                         to extract confidential information from the kernel
	>                         are also disabled.


	Configuring Lockdown Mode:

	- `lockdown=integrity` is enabled by default on systems with UEFI Secure Boot
	- **The recommended way of making persistent kernel-command-line modifications is via GRUB/GRUB2**
	- This is done with `grub` (Debian/Ubuntu) or `grubby` (RHEL/Fedora) via the boot parameters.

	Get the current lockdown setting:

	```bash
	cat /sys/kernel/security/lockdown
	```

	**Setting Lockdown Mode on Debian/Ubuntu or Fedora/RHEL**

	```bash
	sudo nano /etc/default/grub
	```

	Change `GRUB_CMDLINE_LINUX=""` to have `GRUB_CMDLINE_LINUX="lockdown=<mode>"` *appended* (if there are already other CMDLINE parameters).

	Mode can be one of `none`, `integrity`, or `confidentiality`

	EXAMPLE: `GRUB_CMDLINE_LINUX="lockdown=integrity"`

	After making any changes:

	```bash
	# Debian / Ubuntu
	sudo update-grub

	# Fedora / RHEL
	sudo grub2-mkconfig > /dev/null
	```

	**Setting Lockdown Mode on Raspberry Pi**

	This file points to all of the boot parameters, typically in the same directory:

	```txt
	/boot/firmware/config.txt
	```

	To modify a kernel command line parameter as you would in /etc/default/grub:

	```bash
	sudo echo 'lockdown=confidentiality' >> /boot/firmware/nobtcmd.txt
	```

	**All Distros**

	No matter which Linux distribution you're making these changes on, to complete the process you'll need to reboot.

	```bash
	# Reboot after making changes
	sudo systemctl reboot
	```

	To verify the changes on reboot:

	```bash
	cat /sys/kernel/security/lockdown
	none [integrity] confidentiality
	```

??? "CPU Vulnerabilities & Mitigations"

	This was originally discovered on the Ubuntu Security Podcast / Ubuntu blog. The original source will need to be linked and added if it can be tracked down.

	Running this command will enumerate all existing mitigiations, issues, or otherwise, affecting the current CPU. This can be run from both a guest VM or the host machine.

	```bash
	head -n-0 /sys/devices/system/cpu/vulnerabilities/*
	```


### :material-magnify-scan: Threat Hunting

??? abstract "Pivot Atlas"

	A visualization of paths in threat intelligence.

	- <https://gopivot.ing/>
	- <https://github.com/korniko98/pivot-atlas>

??? abstract "LOLRMM"

	> Welcome to LOLRMM (Living Off the Land Remote Monitoring and Management), a community-driven project that provides a curated list of Remote Monitoring and Management (RMM) tools that could potentially be abused by threat actors. Our mission is to assist security professionals in staying informed about these tools and their potential for misuse, providing the community a catalog of these tools which can be used for threat hunting, detection and prevention policy creations.

	- <https://lolrmm.io/>
	- <https://github.com/magicsword-io/LOLRMM>

??? question "pspy"

	`pspy` is potentially the most useful application for examining system activity in real time. Because of this, it's as much a threat hunting tool as it is a threat.

	Static and linked binaries are available to download from the GitHub release page.

	- <https://github.com/DominicBreuker/pspy>

	```bash
	## pspy - version: v1.2.0 - Commit SHA: 9c63e5d6c58f7bcdc235db663f5e3fe1c33b8855

	curl -LfO 'https://github.com/DominicBreuker/pspy/releases/download/v1.2.0/pspy32'
	7cd8fd2386a30ebd1992cc595cc1513632eea4e7f92cdcaee8bcf29a3cff6258  pspy32

	curl -LfO 'https://github.com/DominicBreuker/pspy/releases/download/v1.2.0/pspy32s'
	0265a9d906801366210d62bef00aec389d872f4051308f47e42035062d972859  pspy32s

	curl -LfO 'https://github.com/DominicBreuker/pspy/releases/download/v1.2.0/pspy64'
	f7f14aa19295598717e4f3186a4002f94c54e28ec43994bd8de42caf79894bdb  pspy64

	curl -LfO 'https://github.com/DominicBreuker/pspy/releases/download/v1.2.0/pspy64s'
	c769c23f8b225a2750768be9030b0d0f35778b7dff4359fa805f8be9acc6047f  pspy64s
	```

??? bug "YARA-X"

	> YARA-X is a re-incarnation of YARA, a pattern matching tool designed with malware researchers in mind. This new incarnation intends to be faster, safer and more user-friendly than its predecessor. The ultimate goal of YARA-X is replacing YARA as the default pattern matching tool for malware researchers.

	The GitHub releases page has static rust binaries for all platforms on x86_64 and aarch64.

	- <https://github.com/VirusTotal/yara-x>
	- <https://virustotal.github.io/yara-x/>

??? bug "YARA"

	**YARA-X is the rewrite of YARA in rust. The original YARA is still being maintained, but is now in maintenance mode.**

	Malware rule, pattern, and classification Language. Yara can take a pattern or rule file, and look at other files or processes either on a live system, or offline. This includes disk images or memory dumps, text dumps of strings, and more.

	- <https://github.com/VirusTotal/yara>
	- <https://yara.readthedocs.io/en/stable/>

??? example "yarGen"

	Programmatic YARA rule generation.

	- <https://github.com/Neo23x0/yarGen>

??? example "YARA-Rules Repository"

	- <https://github.com/Yara-Rules/rules>

??? bug "RITA"

	> Real Intelligence Threat Analytics (RITA) is a framework for detecting command and control communication through network traffic analysis.

	- <https://github.com/activecm/rita>

	RITA is possibly the ultimate open-source network threat hunting tool. Using Zeek logs, it can determine:

	> - Beaconing Detection: Search for signs of beaconing behavior in and out of your network
	> - Long Connection Detection: Easily see connections that have communicated for long periods of time
	> - DNS Tunneling Detection: Search for signs of DNS based covert channels
	> - Threat Intel Feed Checking: Query threat intel feeds to search for suspicious domains and hosts

	The deployment method has changed since they have moved to using Ansible. It can be dropped onto the local system with:

	```bash
	./install_rita.sh "localhost"
	```

	Or one-or-more remote systems by passing a comma-separated list of endpoints to the installer like this:

	```bash
	./install_rita.sh "root@<ip_1>,<ip_2>,myhost.internal"
	```

	A RITA "server" can ingest Zeek logs into multiple data sets, either on a recurring / rolling basis as part of a crontask or as needed into unique data sets. This means you can continue to add to specific data sets and perform analysis of specific networks over time.


??? danger "Zeek"

	> Zeek is a powerful network analysis framework that is much different from the typical IDS you may know.

	- <https://zeek.org/>
	- <https://github.com/zeek/zeek>

	Zeek is the tool you'll want to use to create the necessary logs to ingest with RITA for network threat hunting. Zeek itself doesn't need to be running on every endpoint, you can simply write and log packet captures of network activity using something like `netsh`, `pktmon`, `tshark` or `tcpdump` to be sent to a central logging server where Zeek can transform those captures into Zeek logs.

	If you're using the built-in Windows `netsh` and `pktmon` tools, you'll likely need to convert the capture files into pcaps with [etl2pcapng](https://github.com/microsoft/etl2pcapng).

??? danger "Suricata"

	> Suricata is a network Intrusion Detection System, Intrusion Prevention System and Network Security Monitoring engine developed by the OISF and the Suricata community.

	- <https://suricata.io/download/>
	- <https://github.com/OISF/suricata>

??? danger "Velociraptor"

	Agent based incident response tool.

	- <https://docs.velociraptor.app/>
	- <https://github.com/Velocidex/velociraptor>

??? danger "Chainsaw"

	> Chainsaw provides a powerful first-response capability to quickly identify threats within Windows forensic artefacts such as Event Logs and the MFT file. Chainsaw offers a generic and fast method of searching through event logs for keywords, and by identifying threats using built-in support for Sigma detection rules, and via custom Chainsaw detection rules.

	- <https://github.com/countercept/chainsaw>

??? danger "Hayabusa"

	> Hayabusa is a sigma-based threat hunting and fast forensics timeline generator for Windows event logs.

	- <https://github.com/Yamato-Security/hayabusa>

??? danger "OSQuery"

	- <https://github.com/osquery/osquery>

??? danger "BeaKer"

	- <https://github.com/activecm/BeaKer>

??? bug "Raccine"

	- <https://github.com/Neo23x0/Raccine>

??? example "SIGMA"

	General signature format for SIEM systems.

	- <https://github.com/SigmaHQ/sigma>
	- <https://github.com/SigmaHQ/sigma/tree/master/rules/windows/builtin>

??? example "Canary Tokens"

	Active defense alerts using secrets, commands, documents, files and more.

	- <https://canarytokens.org/generate#>
	- <https://blog.thinkst.com/p/canarytokensorg-quick-free-detection.html>
	- <https://notes.huskyhacks.dev/notes/content-creators-i-will-teach-you-cyber-jiu-jitsu>

??? bug "iVerify"

	Discovered on [Schneier's blog post: Detecting Pegasus Infections](https://www.schneier.com/blog/archives/2024/12/detecting-pegasus-infections.html).

	It's able to do this through diagnostic data and system information without needing (or being able) to read any data from applications or files.

	- <https://iverify.io/products/basic>
	- <https://iverify.io/blog/engineering-threat-hunting-for-ios-and-android>
	- <https://iverify.io/frequently-asked-questions>

??? danger "MISP (Malware Information Sharing Platform)"

	> MISP Project - Open Source Threat Intelligence Platform & Open Standards For Threat Information Sharing.

	- <https://github.com/MISP>

??? danger "The Hive Project (IR Platform)"

	An open source IR platform.

	> One Case Management Platform for all SOCs, CERTs & CSIRTs

	- <https://github.com/TheHive-Project>
	- <https://strangebee.com/>
	- <https://thehive-project.org/> (old url)

??? bug "Elastic Detection Rules"

	> Detection Rules is the home for rules used by Elastic Security. This repository is used for the development, maintenance, testing, validation, and release of rules for Elastic Security's Detection Engine.

	- <https://github.com/elastic/detection-rules/tree/main>

??? danger "SquareX (Browser Detection and Response)"

	SquareX has done [a lot of interesting research](https://sqrx.com/research) into browser-based attacks. The browser is one of the most critical points of failure, and is still kind of esoteric when it comes to applying defenses. They plan to release research throughout 2025 that focuses on attack paths in browsers exploiting functionality that cannot be easily patched.

	- <https://sqrx.com/>

??? example "rkchk"

	> Rust Linux Kernel Module designed for LKM rootkit detection.

	Discovered on [PSW #867](https://securityweekly.com/psw-867), this is a proof-of-concept kernel module to detect other LKM-based rootkits. The README has a list of LKM rootkits it has been tested against.

	- <https://github.com/thalium/rkchk>
	- <https://blog.thalium.re/posts/linux-kernel-rust-module-for-rootkit-detection/>


## :fontawesome-regular-rectangle-list: GRC

All things standards, configuration, compliance, and policy related.

??? danger "MITRE ATT&CK"

	> MITRE ATT&CK is a globally-accessible knowledge base of adversary tactics and techniques based on real-world observations.

	- <https://attack.mitre.org/>
	- <https://github.com/mitre/cti>
	- <https://attack.mitre.org/resources/working-with-attack/> (the "learn more" sections have complete download lists of the frameworks as xlsx)
	- <https://attack.mitre.org/docs/enterprise-attack-v9.0/enterprise-attack-v9.0-techniques.xlsx>

??? abstract "MITRE CWE"

	> A community developed list of software and hardware weaknesses that can become vulnerabilities.

	- <https://cwe.mitre.org/index.html>
	- <https://cwe.mitre.org/top25/archive/2021/2021_cwe_top25.html> (great historical reference)

??? abstract "OpenSCAP"

	> Security automation content in SCAP, Bash, Ansible, and other formats.

	These resources primarily focus on Unix-like operating systems. Windows support is no longer maintained as of the time of writing this.

	- <https://github.com/ComplianceAsCode/content> (bash and ansible deployment)
	- <https://www.open-scap.org/security-policies/choosing-policy/> (list of policies)

??? abstract "STIG"

	> Security Technical Implementation Guides (STIGs) by The United States Department of Defense specify how government computers must be configured and managed.

	- <https://public.cyber.mil/stigs/>

	The majority of the STIG policies (for Unix-like machines and browsers) can be viewed online through OpenSCAP's project page, and can be deployed through bash or Ansible using the ComplianceAsCode GitHub release files.

	- <https://www.open-scap.org/>
	- <https://www.open-scap.org/security-policies/choosing-policy/>
	- <https://github.com/ComplianceAsCode/content/releases>

??? abstract "CIS Benchmarks"

	> The CIS Benchmarks are prescriptive configuration recommendations for more than 25+ vendor product families. They represent the consensus-based effort of cybersecurity experts globally to help you protect your systems against threats more confidently.

	- <https://www.cisecurity.org/cis-benchmarks>

	The majority of the CIS policies (for Unix-like machines and browsers) can be viewed online through OpenSCAP's project page, and can be deployed through bash or Ansible using the ComplianceAsCode GitHub release files.

	- <https://www.open-scap.org/>
	- <https://www.open-scap.org/security-policies/choosing-policy/>
	- <https://github.com/ComplianceAsCode/content/releases>

??? abstract "Microsoft Baselines"

	The download center link has all of the baselining tools available, including LGPO.exe and the PolicyAnalyzer.

	The idea with the .PolicyRules files is they are configurations that are pre-made by Microsoft and ready to be installed using LGPO.exe

	You can do all of this manually with PowerShell, and you will ultimately want to familiarize yourself with the descriptions of each setting should you run into any issues, but this will save a ton of time in getting things up and running.

	Use PolicyAnalyzer.exe to view the `*.PolicyRules` files, compare them to other `*.PolicyRules` files, or even your current system settings.

	The remaining files are the raw policies for each "thing", including Windows 10 and 11 endpoints, Windows Server, Microsoft Edge, and M365 apps. When applied they create a hardened environment from a security perspective while maintaining functionality.

	- [windows-security-baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines)
	- [Microsoft Download Center: Security Baselines](https://www.microsoft.com/download/details.aspx?id=55319)

??? abstract "Software Bill of Materials (SBOM)"

	⚠️ TO DO ⚠️


## :material-debug-step-over: Reverse Engineering

??? bug "Ghidra"

	> Ghidra is a software reverse engineering (SRE) framework.

	- <https://github.com/NationalSecurityAgency/ghidra>

??? bug "Ghidriff"

	> Python Command-Line Ghidra Binary Diffing Engine.

	- <https://github.com/clearbluejar/ghidriff>

??? bug "GhidraMCP"

	> ghidraMCP is an Model Context Protocol server for allowing LLMs to autonomously reverse engineer applications. It exposes numerous tools from core Ghidra functionality to MCP clients.

	See the videos in the README for a demo and install steps.

	- <https://github.com/LaurieWired/GhidraMCP>

??? bug "GEF"

	> GEF (pronounced "Jeff") is a set of commands for x86/64, ARM, MIPS, PowerPC and SPARC to assist exploit developers and reverse-engineers when using old school GDB. It provides additional features to GDB using the Python API to assist during the process of dynamic analysis and exploit development. Application developers will also benefit from it, as GEF lifts a great part of regular GDB obscurity, avoiding repeating traditional commands, or bringing out the relevant information from the debugging runtime.

	- <https://github.com/hugsy/gef>

	In addition to the easy install options in the GitHub README, you can also install GEF directly from GitHub by downloading the latest [gef.py](https://github.com/hugsy/gef/raw/refs/heads/main/gef.py) file to `$HOME/.gef.py`, and sourcing that file from `~/.gdbinit` like this:

	```txt
	# Installs GDB Enhanced Features (GEF)
	source ~/.gef.py
	```

??? bug "Cutter"

	> Cutter is a free and open-source reverse engineering platform powered by rizin. It aims at being an advanced and customizable reverse engineering platform while keeping the user experience in mind. Cutter is created by reverse engineers for reverse engineers.

	Cutter is an excellent macOS, Linux and Windows binary disassembler + decompiler. The GitHub releases page has ready to use AppImages for 64-bit Linux.

	- <https://github.com/rizinorg/cutter>


## :material-shield-bug-outline: Malware Analysis

??? bug "DidierStevensSuite"

	Numerous, essential, forensics and analysis tools.

	- <https://github.com/DidierStevens/DidierStevensSuite>
	- <https://github.com/DidierStevens/Beta>

??? bug "Qu1cksc0pe"

	An all-in-one malware analysis tool, excellent for triage. Originally discovered on [this SANS diary](https://isc.sans.edu/diary/29984). The diary post has an alternate docker file available to use.

	- <https://github.com/CYB3RMX/Qu1cksc0pe>
	- <https://isc.sans.edu/diary/29984>

??? bug "MalAPI"

	Common Windows API calls used by malware.

	- <https://malapi.io/>

??? bug "CAPA"

	> The FLARE team's open-source tool to identify capabilities in executable files.

	Has release binaries for Windows, macOS, and Linux.

	- <https://github.com/mandiant/capa>

??? bug "FLOSS"

	> FLARE Obfuscated String Solver - Automatically extract obfuscated strings from malware.

	Available as stand-alone release binaries for Windows, macOS, and Linux or as a python library.

	- <https://github.com/mandiant/flare-floss>
	- [Installation](https://github.com/mandiant/flare-floss/blob/master/doc/installation.md)
	- [Theory](https://github.com/mandiant/flare-floss/blob/master/doc/theory.md)

	To simply dump static strings (quick):

	```bash
	floss -n 10 --only static --color always -v /path/to/sample
	```

	The other methods used to extract strings (stack, tight, decoded) will run the engine FLOSS uses to deobfuscate strings that may only be seen at runtime of the file. This can significantly increase the time it takes for FLOSS to do its thing.

**Archive Analysis**

??? example "zipdump.py"

	> zipdump is a tool to analyze ZIP files.

	- <https://github.com/DidierStevens/DidierStevensSuite/blob/master/zipdump.py>

	```bash
	zipdump.py file.zip
	zipdump.py -s <obj> file.zip
	zipdump.py -y /path/to/yara/rules file.zip
	```

??? example "zipdetails"

	> zipdetails - display the internal structure of zip files.

	- <https://github.com/pmqs/zipdetails>

	This is often built-in on Linux systems that have perl installed.

	```bash
	zipdetails --walk file.zip
	```


### :material-bug-check: Known Samples

??? bug "xz-utils Backdoor"

	> Malicious code was discovered in the upstream tarballs of xz, starting with version 5.6.0. Through a series of complex obfuscations, the liblzma build process extracts a prebuilt object file from a disguised test file existing in the source code, which is then used to modify specific functions in the liblzma code. This results in a modified liblzma library that can be used by any software linked against this library, intercepting and modifying the data interaction with this library.

	- <https://nvd.nist.gov/vuln/detail/cve-2024-3094>
	- <https://isc.sans.edu/diary/30802>
	- <https://gist.github.com/smx-smx/a6112d54777845d389bd7126d6e9f504>

??? bug "Unicode Steganography & Google Calendar C2"

	[NPM Attack Leveraging Unicode Steganography and Google Calendar C2](https://www.veracode.com/resources/sophisticated-npm-attack-leveraging-unicode-steganography-and-google-calendar-c2/)

	Check the screenshot of the hexdump, the many dots following the `|` character are the obfuscated glyphs carrying the base64 data in their low byte. This is only a small piece of this research, but the invisible unicode characters are likely the most interesting part.

	The research does the best job of unwinding this, but essentially:

	- A .js file had a decode()-to-eval() happening on (what seems like) a single `|` character, which makes no sense at first glance
	- The [Variation Selectors Supplement](https://en.wikipedia.org/wiki/Variation_Selectors_Supplement) range (U+E0100 to U+E01EF) was used to hide base64 data
	- This provides 240 possible characters, base64 only requires 64 characters `[A-Za-z0-9+/]` with `=` for padding
	- These characters have no "glyph", and are therefore *invisible*
	- The key here is `xx` in `U+E01xx`, which remember the available range is U+E0100 to U+E01EF, offered enough space and variation to store valid base64 data
	- This is only "visible" by hexdumping the .js file

	**Demo**

	The easiest way to visualize this is using the [`chr()`](https://docs.python.org/3/library/functions.html#chr) function in python:

	```python3
	# Prints the copyright symbol
	print(chr(0x00A9))

	# Prints one of these invisible glyphs
	print(chr(0xE0100))
	```

	**Detection**

	- Line length
	- Hexdump
	- Changing `eval()` to `console.log()`

	Despite how awesome this technique is, it eventually has to decode itself to plaintext to execute. This will likely appear in some type of log or network capture.


## :octicons-cpu-16: Firmware


### :octicons-info-16: Information

??? abstract "bootloaders.io"

	> bootloaders.io is a curated list of known malicious bootloaders for various operating systems. The project aims to assist security professionals in staying informed and mitigating potential threats associated with bootloaders.

	- <https://github.com/magicsword-io/bootloaders>

??? abstract "DBX Update Process"

	- <https://eclypsium.com/2022/07/26/firmware-security-realizations-part-1-secure-boot-and-dbx/>


### :octicons-gear-24: Projects

??? info "Coreboot"

	- <https://doc.coreboot.org/>

??? info "EDK2 / Tianocore"

	- <https://github.com/tianocore/edk2>

??? info "System76 Open Firmware"

	> An open source distribution of firmware utilizing coreboot, EDK2, and System76 firmware applications

	- <https://github.com/system76/firmware-open>
	- [Secure Boot support was added in 2023-04-03](https://github.com/system76/firmware-open/blob/master/docs/uefi.md)

??? info "LVFS"

	Linux Vendor Firmware Service.

	- <https://fwupd.org/>
	- <https://github.com/fwupd/fwupd>

??? abstract "ChipSec"

	> CHIPSEC is a framework for analyzing the security of PC platforms including hardware, system firmware (BIOS/UEFI), and platform components. It includes a security test suite, tools for accessing various low level interfaces, and forensic capabilities. It can be run on Windows, Linux, and UEFI shell.

	- <https://github.com/chipsec/chipsec>

??? bug "EMBA"

	EMBA was discovered through Paul's Security Weekly. It's been covered in too many episodes to pinpoint which one *I* initially heard it from.

	> EMBA is designed as the central firmware analysis and SBOM tool for penetration testers, product security teams, developers and responsible product managers. It supports the complete security analysis process starting with firmware extraction, doing static analysis and dynamic analysis via emulation, building the SBOM and finally generating a web based vulnerability report. EMBA automatically discovers possible weak spots and vulnerabilities in firmware. Examples are insecure binaries, old and outdated software components, potentially vulnerable scripts, or hard-coded passwords. EMBA is a command line tool with the possibility to generate an easy-to-use web report for further analysis.

	EMBA requires *a lot* of compute resources. See the [prerequisites](https://github.com/e-m-b-a/emba/wiki/Installation#prerequisites) for details. For reference, your EMBA VM should have 8vCPU's and 16GB RAM as the *minimum*.

	- <https://github.com/e-m-b-a/emba>

??? bug "OFRAK"

	OFRAK allows you to unpack, modify, and repack binaries.

	> It supports a range of embedded firmware file formats beyond userspace executables, including: compressed filesystems, compressed & checksummed firmware, bootloaders and RTOS/OS kernels.

	- <https://github.com/redballoonsecurity/ofrak>
	- [Red Balloon Security](https://redballoonsecurity.com/)

??? info "UEFITool"

	UEFI firmware image editor and viewer.

	- <https://github.com/LongSoft/UEFITool>

??? info "UEFI Firmware Parser"

	- <https://github.com/theopolis/uefi-firmware-parser>

??? abstract "Flashrom"

	Read, write, edit firmware.

	- <https://github.com/flashrom/flashrom>


### :material-bug-check: Vulnerabilities

??? bug "BootHole"

	This includes the vulnerability check for both bash and PowerShell.

	- <https://github.com/eclypsium/BootHole>

??? danger "baton drop (CVE-2022-21894)"

	> Windows Boot Applications allow the truncatememory setting to remove blocks of memory containing "persistent" ranges of serialised data from the memory map, leading to Secure Boot bypass.

	- <https://github.com/Wack0/CVE-2022-21894>

??? bug "LogoFAIL"

	> The Binarly REsearch team investigates vulnerable image parsing components across the entire UEFI firmware ecosystem and finds all major device manufacturers are impacted on both x86 and ARM-based devices.
	>
	> This attack vector can give an attacker an advantage in bypassing most endpoint security solutions and delivering a stealth firmware bootkit that will persist in an ESP partition or firmware capsule with a modified logo image.

	- <https://www.binarly.io/blog/the-far-reaching-consequences-of-logofail>

??? bug "GRUB Unpatched for 15 Months in Major Distros"

	Discovered on [PSW #867](https://securityweekly.com/psw-867), GRUB has been vulnerable to UEFI / boot-level attacks for 15+ months, and none of the major distros have integrated the patches as of March in 2025.

	- [Phoronix Post by Michael Larabel](https://www.phoronix.com/news/GRUB2-73-Patches-Security-2025)
	- [GRUB2 Mailing List Thread Detailing the 73 Patches](https://lists.gnu.org/archive/html/grub-devel/2025-02/msg00024.html)

	A few points based on the show notes and the article:

	- If Microsoft doesn't update the DBX or SBAT to prevent loading these versions of GRUB, you can use a vulnerable version of GRUB via USB boot to bypass Secure Boot
	- This potentially allows USB-based boot attacks to bypass GPG signed boot, GRUB passwords, and possibly full disk encryption
	- Also includes a vulnerability similar to [LogoFAIL](https://www.binarly.io/blog/the-far-reaching-consequences-of-logofail), exploiting image parsers


## :material-magnify: Forensics

??? question "uac (Unix-like Artifacts Collector)"

	> UAC is a Live Response collection script for Incident Response that makes use of native binaries and tools to automate the collection of AIX, ESXi, FreeBSD, Linux, macOS, NetBSD, NetScaler, OpenBSD and Solaris systems artifacts. It was created to facilitate and speed up data collection, and depend less on remote support during incident response engagements.

	- <https://github.com/tclahr/uac>

	UAC is primarily an **evidence collection tool**. This isn't something like [linpeas](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS) that will alert you to possible leads as it's gathering evidence. It's a ton of output, and is a haystack in which you'd be trying to find a very small needle if you didn't already have an idea of what you're looking for. With this in mind, there are a few effective ideas on how to leverage this tool:

	- Assume you're compromised, hit each endpoint with UAC and pull the resulting evidence back to your IR machine
	- Investigate supsicious activity with system internals, using what you know while UAC runs
	- Use [linpeas](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS) to assess endpoints, it's not just a hacking tool, it will find IOC's

	If you have a possible lead or IOC, then your UAC evidence becomes invaluable. With the evidence back on your IR machine:

	- You can of course dig into specific evidence based on your potential IOC's
	- You could also use **[YARA](https://github.com/VirusTotal/yara)** to hit the entire UAC evidence folder for IOC's, which is incredibly fast


### :material-memory-arrow-down: Memory Acquisition

??? danger "avml (Acquire Volatile Memory for Linux)"

	Do this remotely with ssh + avml (acquire volatile memory for linux).

	- <https://github.com/microsoft/avml>


??? danger "lmg (Linux Memory Grabber)"

	Do this remotely with ssh + lmg (linux memory grabber).

	- <https://github.com/halpomeranz/lmg>


## :material-search-web: OSINT

!!! tip "IntelTechniques"

	IntelTechniques is the entity behind the Privacy, Security, and OSINT show, which was a podcast that ran from 2015 through 2023. The final episode was published September 22, 2023, and some of the episodes are still available on the site. They also create various books, guides, and even a training course with a certification in OSINT. This is one of the best resources and starting points for all things OSINT and privacy related.

	The most practical guides on the resources page, particularly for people in the US, are the opt-out and credit freeze lists. These are perfect for anyone (including non-technical people) to use as an alternative to signing up for things like identity monitoring. The other guides available on this page go in depth on topics like operating systems, firewalls, and VPN configuration.

	- [Resources](https://inteltechniques.com/links.html) (opt-out, configuration, and other guides)

	The search tools are browser-based queries that happen locally from *your* browser. If you read the source code you could replicate what they're doing manually, or programmatically via other tools. This is covered in detail in the OSINT Techniques book.

	- [Search Tools](https://inteltechniques.com/tools/index.html)

!!! info "infosec.exchange/@mishaal"

	Mishaal frequently shares current and new OSINT techniques on Mastodon (see the Blogs & Authors section below for additional details).

	- <https://infosec.exchange/@mishaal>


### :material-network: Internet Research

??? info "VirusTotal"

	In addition to malware research, VirusTotal can also be used to simply review information tied to a specific "thing" (e.g. file, domain, URL).

	The VT API has a 500 requests per day, 4 per minute limit.

	- <https://www.virustotal.com/>

??? question "Shodan"

	A search engine for devices.

	- <https://www.shodan.io/>

??? question "ARIN Whois-RWS"

    > - [Whois-RWS web interface](http://whois.arin.net/ui/): Enter your query term in the Search Whois-RWS field.
    > - [Whois-RWS API](https://www.arin.net/resources/registry/whois/rws/api/): You can write programs or scripts that use ARIN's Whois-RWS API.
	>
	> You can also access Whois-RWS using a [command-line interface](https://www.arin.net/resources/registry/whois/rws/cli/).

	[Whois-RWS API Documentation](https://www.arin.net/resources/registry/whois/rws/api/)

??? abstract "Wayback Machine (Internet Archive)"

	The Wayback Machine is a project by the Internet Archive. It's an effort to preserve the entire internet by taking snapshots of sites at various times throughout history. Browse, search, and explore entirely across snapshots (in other words, links within archived pages typically point to the closest point-in-time of the target page's archived snapshot, if one exists).

	- <https://web.archive.org/>

??? info "Hurrican Electric"

	> Hurricane Electric operates its own global IPv4 and IPv6 network and is considered the largest IPv6 backbone in the world as measured by number of networks connected.

	There's also an iOS and Android application that provides a suite of [network tools](https://networktools.he.net/) on the go.

	- [BGP Toolkit](https://bgp.he.net/) shows information about your connection.
	- [Looking Glass](https://lg.he.net/) allows you to make network queries for for BGP, ping, and traceroute.

??? info "crt.sh"

	Certificate search.

	> Enter an Identity (Domain Name, Organization Name, etc), a Certificate Fingerprint (SHA-1 or SHA-256) or a crt.sh ID.

	- <https://crt.sh>
	- <https://github.com/crtsh>

??? question "ipinfo.io"

	IP address data, this site was originally discovered in TCM's ethical hacking course videos on YouTube as a way to get your current IP address, and lookup other IP addresses. Their GitHub has a CLI utility to use with the API. See their [pricing](https://ipinfo.io/pricing) for usage details and example data, from the free tier up to enterprise.

	- <https://ipinfo.io/>
	- <https://ipinfo.io/what-is-my-ip>
	- <https://github.com/ipinfo>

	The easiest way to interact with the service is via their website with `curl` to check your IP. This does not require auth or any subscription to check.

	```bash
	curl https://ipinfo.io/json
	```


### :material-card-account-details: Identity Research

Services that show what an identity has exposed, and where. Useful both defensively and for investigations.

??? question "Have I Been Pwned"

	Have I Been Pwned (HIBP) is a free service for checking whether an email address, domain, or password has appeared in a known data breach. It was created in 2013 and is run by [Troy Hunt](https://www.troyhunt.com/).

	- <https://haveibeenpwned.com/>
	- <https://github.com/HaveIBeenPwned>

	**Using it for Active Defense**

	- Search for email addresses that have appeared in a breach
	- Learn of new breaches
	- Subscribe and get notified when any of your addresses appear in a breach
	- The dashboard is a newer feature, supports passkeys, and allows for domain-wide monitoring
	- There's an API and MCP server


### :octicons-file-code-24: Vulnerability Research

Sources used when attempting to triage and produce a proof-of-concept exploit or demonstrate risk.

??? example "NIST / NVD"

	National Institute of Standards and Technology.

	- <https://www.nist.gov/>
	- <https://csrc.nist.gov/Topics/technologies/software-firmware/bios>

	The NVD (National Vulnerability Database) is a resource for researching vulnerabilities.

	- <https://nvd.nist.gov/>

??? success "CISA / KEV"

	Cybersecurity & Infrastructure Security Agency. Follow the KEV (known-exploited-vulnerabilities-catalog).

	- <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>
	- <https://www.cisa.gov/publication/cyber-essentials-toolkits>

??? abstract "CVE.ORG"

	> Identify, define, and catalog publicly disclosed cybersecurity vulnerabilities.

	- <https://www.cve.org/>
	- <https://cve.mitre.org/> (old site)
	- <https://github.com/CVEProject/cvelistV5> (CVE cache of the official CVE List in CVE JSON 5 format)

??? question "CVEMap"

	> Navigate the Common Vulnerabilities and Exposures (CVE) jungle with ease using CVEMAP, a command-line interface (CLI) tool designed to provide a structured and easily navigable interface to various vulnerability databases.
	>
	> CVEMap CLI is built on top of the CVEMap API that requires API Token from ProjectDiscovery Cloud Platform that can be configured using environment variable named PDCP_API_KEY or using interactive -auth option.

	- <https://github.com/projectdiscovery/cvemap>

	References within the README:

	- **[National Vulnerability Database (NVD)](https://nvd.nist.gov/developers)**: Comprehensive CVE vulnerability data.
	- **[Known Exploited Vulnerabilities Catalog (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)**: Exploited vulnerabilities catalog.
	- **[Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/data_stats)**: Exploit prediction scores.
	- **[HackerOne](https://hackerone.com/hacktivity/cve_discovery)**: CVE discoveries disclosure.
	- **[Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates)**: Vulnerability validation templates.
	- **[Trickest CVE](https://github.com/trickest/cve) / [PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub/)** GitHub Repository: Vulnerability PoCs references.

??? bug "Google OSV (Open Source Vulnerabilities)"

	> An open, precise, and distributed approach to producing and consuming vulnerability information for open source.

	OSV is a project and service developed by Google. All advisories in this database use the OpenSSF OSV format, which was developed in collaboration with open source communities.

	- <https://osv.dev/>
	- <https://google.github.io/osv.dev/>

??? bug "Exploit-DB"

	`searchsploit` (<https://www.kali.org/tools/exploitdb/>) might have different results than the online exploit-db database.

	> The Exploit Database is a CVE compliant archive of public exploits and corresponding vulnerable software, developed for use by penetration testers and vulnerability researchers. Our aim is to serve the most comprehensive collection of exploits gathered through direct submissions, mailing lists, as well as other public sources, and present them in a freely-available and easy-to-navigate database. The Exploit Database is a repository for exploits and proof-of-concepts rather than advisories, making it a valuable resource for those who need actionable data right away.

	- <https://www.exploit-db.com/>

??? danger "GitHub Advisory Database"

	> Security vulnerability database inclusive of CVEs and GitHub originated security advisories from the world of open source software.

	- <https://github.com/advisories>

??? info "Ubuntu Security Notices"

	> Developers issue an Ubuntu Security Notice when a security issue is fixed in an official Ubuntu package.
	>
	> To report a security vulnerability in an Ubuntu package, please contact the Security Team.
	>
	> The Security Team also produces OVAL files for each Ubuntu release. These are an industry-standard machine-readable format dataset that contain details of all known security vulnerabilities and fixes relevant to the Ubuntu release, and can be used to determine whether a particular patch is appropriate. OVAL files can also be used to audit a system to check whether the latest security fixes have been applied.

	- <https://ubuntu.com/security/notices>

??? bug "Red Hat Bugzilla"

	Here you can search the entirety of Red Hat's Bugzilla instance for security notices or fixes. This isn't limited to just RHEL, but any project tracked here. For example, set the "Product" to `Fedora` and "Summary contains all of the strings" to `CVE` and sort results by "Last Changed" to see the latest issues being addressed and their current state.

	- <https://bugzilla.redhat.com/query.cgi?format=advanced>

??? danger "Google Project Zero"

	Zero day and exploit research.

	- <https://googleprojectzero.blogspot.com/>

??? danger "snyk.io (Vulnerability Database)"

	- <https://security.snyk.io>

??? danger "wpscan (Vulnerability Database)"

	- <https://wpscan.com/wordpresses/>
	- <https://wpscan.com/themes>
	- <https://wpscan.com/plugins>

??? danger "Vulners (nmap NSE script)"

	>  For each available CPE the script prints out known vulns (links to the correspondent info) and correspondent CVSS scores.

	- <https://nmap.org/nsedoc/scripts/vulners.html>


### :material-bug: Malware Research

??? bug "VirusTotal"

	The ultimate resource for malware information, connections, and behavior.

	The VT API has a 500 requests per day, 4 per minute limit.

	- <https://www.virustotal.com/>

??? bug "abuse.ch"

	> Independent, community-driven cyber threat intelligence.

	- <https://abuse.ch/>
	- <https://bazaar.abuse.ch/> (live malware samples)
	- <https://urlhaus.abuse.ch/>

??? bug "ANY.RUN"

	Cloud-based live malware analysis.

	- <https://app.any.run/>

??? question "URLScan"

	Third-party URL scanning.

	> urlscan.io is a free service to scan and analyse websites. When a URL is submitted to urlscan.io, an automated process will browse to the URL like a regular user and record the activity that this page navigation creates. This includes the domains and IPs contacted, the resources (JavaScript, CSS, etc) requested from those domains, as well as additional information about the page itself. urlscan.io will take a screenshot of the page, record the DOM content, JavaScript global variables, cookies created by the page, and a myriad of other observations. If the site is targeting the users one of the more than 900 brands tracked by urlscan.io, it will be highlighted as potentially malicious in the scan results.
	>
	> urlscan.io itself is a free service, but we also offer commercial products for heavy users and organisations that need additional insight.

	- <https://urlscan.io>

??? danger "GREYNOISE"

	> GreyNoise empowers your security team to work on the most urgent and critical threats without being overwhelmed by noisy, low-priority alerts. We provide real-time, verifiable threat intelligence powered by a global network of proprietary sensors.

	The API has a 50 searches per week limit.

	- <https://viz.greynoise.io/>
	- <https://docs.greynoise.io/docs/using-the-greynoise-community-api>

??? bug "vxunderground"

	A collection of malware samples, code, and research.

	- <https://github.com/vxunderground/MalwareSourceCode>
	- <https://github.com/vxunderground/ThreatIntelligenceDiscordBot>

??? bug "theZoo"

	> theZoo is a project created to make the possibility of malware analysis open and available to the public.

	- <https://github.com/ytisf/theZoo>

??? bug "Joe Security / JoeSandbox"

	- <https://github.com/joesecurity>
	- <https://www.joesecurity.org/>

??? bug "PhishTank"

	> PhishTank is a collaborative clearing house for data and information about phishing on the Internet. Also, PhishTank provides an open API for developers and researchers to integrate anti-phishing data into their applications at no charge.

	- <https://www.phishtank.com>
	- <https://www.phishtank.com/faq.php>


### :material-file-code: Software Research

??? abstract "Software Heritage"

	Their goal is to build a universal software archive.

	> We collect and preserve software in source code form, because software embodies our technical and scientific knowledge and humanity cannot afford the risk of losing it.

	- <https://www.softwareheritage.org/>
	- [Browse the archive](https://archive.softwareheritage.org/)

??? abstract "gharchive (GitHub Archive)"

	> GH Archive is a project to record the public GitHub timeline, archive it, and make it easily accessible for further analysis.

	- <https://www.gharchive.org/>
	- <https://github.com/igrigorik/gharchive.org>

	[**Changelog Reports**](https://www.gharchive.org/#daily-reports)

	> Changelog Nightly is the new and improved version of the daily email reports powered by the GH Archive data. These reports ship each day at 10pm CT and unearth the hottest new repos on GitHub. Alternatively, if you want something curated and less frequent, subscribe to Changelog Weekly.


### :fontawesome-solid-gavel: Legal & Corporate Research

!!! abstract "EDGAR"

	> Enjoy free public access to millions of informational documents filed by publicly traded companies and others in the SEC's Electronic Data Gathering, Analysis, and Retrieval (EDGAR) system.

	- <https://www.sec.gov/edgar/search/>

	> Find registration statements, periodic reports, and other forms by typing the name or ticker symbol of a company (CIK lookup info) (confidential treatment orders) (SEC correspondence with issuers)

!!! abstract "Business Entity Search (US)"

	In the US, some states will provide a free and open business entity search. This is typically a good way to verify a company's details and pivot to any additional relevant information such as license numbers.

	Maintaining links to all business entity search pages may be attempted in the future, but there are likely resources out there that do this already.

??? abstract "opencorporates"

	This is something like VirusTotal but for legal entities. The data set is international, and querying the web interface is free. Bulk and API lookups require a paid plan.

	- <https://opencorporates.com/>

??? abstract "Crunchbase"

	Crunchbase is a business information and research database. As of 2026, its focus is on market prediction. [The majority of its data seems to come directly from its venture partners and community contributors](https://about.crunchbase.com/partners).

	Web queries have been free with limited results in the past, while they have "pro", business (commercial / enterprise), and API plans available.

	- <https://www.crunchbase.com/>


### :fontawesome-solid-book-medical: Science & Medical Research

??? abstract "Cochrane Library"

	The Cochrane Library is something like GitHub for science and health research.

	> The Cochrane Library (ISSN 1465-1858) is a collection of databases that contain high-quality, independent evidence to inform healthcare decision-making. The Cochrane Library is owned by Cochrane and published by Wiley.

	- <https://www.cochranelibrary.com/>

	There's a [dedicated page with links to how-to resources and training](https://www.cochranelibrary.com/help/how-to-use) to get started reviewing and using the data. This will point to the [Cochrane Library Training Hub hosted by Wiley](https://www.wiley.com/en-us/solutions-partnerships/customer-success-hub/cochrane-library-training-hub/).

??? example "UK Biobank"

	> UK Biobank is the world's most comprehensive dataset of biological, health and lifestyle information.
	>
	> After personal identifying information is removed from our data on 500,000 participants, scientists from across the world can apply to use it for research that is in the public interest.

	- <https://www.ukbiobank.ac.uk/>
	- <https://github.com/UK-Biobank>

### :lucide-drafting-compass: GEOINT

??? question "U.S. Geological Survey - Earthquake Map"

	Real-time earthquake data, sorted by most recent. Includes a map.

	- <https://earthquake.usgs.gov/earthquakes/map/>

## :material-wallet: Cryptocurrency

??? info "Trezor Wallet"

	Trezor is a physical hardware wallet for cryptocurrency. These devices also have other functionality, such as U2F, FIDO, and WebAuth.

	- <https://trezor.io/>
	- <https://docs.trezor.io/>

	The easiest way to use a Trezor hardware wallet is through the Trezor Suite. Download the Trezor suite AppImage (recommended) and check the signatures:

	- <https://github.com/trezor/trezor-suite/releases>
	- Trezor [signing key via trezor.io](https://trezor.io/security/satoshilabs-2021-signing-key.asc)
	- Trezor [signing key on the Ubuntu Keyserver](https://keyserver.ubuntu.com/pks/lookup?search=EB483B26B078A4AA1B6F425EE21B6950A2ECB65C&fingerprint=on&op=index)

	```
	pub   rsa4096/0xE21B6950A2ECB65C 2021-01-04 [SC]
		Key fingerprint = EB48 3B26 B078 A4AA 1B6F  425E E21B 6950 A2EC B65C
	uid                             SatoshiLabs 2021 Signing Key
	```

	Or access the web version here:

	- <https://suite.trezor.io/web>
	- Chrome (web-USB or `trezord`) or Firefox only
	- `trezord` is a local daemon that was required when only the web version existed

	Install udev rules for the hardware wallet's usb connection: [51-trezor.rules](https://github.com/trezor/trezor-suite/blob/develop/packages/suite-data/files/bin/udev/51-trezor.rules)

	```bash
	sudo cp 51-trezor.rules /etc/udev/rules.d/
	sudo udevadm control --reload
	```

	For reference, Yubico's udev rules with Trezor are here: [70-u2f.rules](https://github.com/Yubico/libu2f-host/blob/master/70-u2f.rules)

	Next, you'll likely need to install the previous FUSE binaries.

	- <https://github.com/appimage/appimagekit/wiki/fuse>

	```bash
	sudo add-apt-repository universe

	# 24.04 and later
	sudo apt install libfuse2t64

	# 22.04 and earlier
	sudo apt install fuse libfuse2

	sudo modprobe fuse
	sudo groupadd fuse

	user="$(whoami)"
	sudo usermod -a -G fuse $user

	sudo systemctl reboot
	```

	If you have usbguard running, when updating the Trezor wallet's firmware, you'll need to "add" it again in the policy list. When the device reboots into bootloader mode for updates, its characteristics change. To usbguard this is a different device.

	```bash
	usbguard list-devices
	sudo usbguard allow-device <id> -p
	```


## :material-robot: Artificial Intelligence

!!! abstract "OWASP AI Exchange"

	The OWASP AI Exchange is a collection of projects related to AI privacy and security. The testing resources are similar to the OWASP Top 10, but for AI.

	- <https://owaspai.org/>
	- <https://github.com/OWASP/www-project-ai-security-and-privacy-guide>
	- [AI Security Testing](https://owaspai.org/docs/5_testing/)


### :material-application-cog: Platforms

??? example ":simple-googlegemini: Google Gemini"

	Google's AI model (previously known as Bard). As of March 2025 it ranks the highest of any model for coding.

	- <https://gemini.google.com>
	- [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961)

	If you don't want your input and output to be used for training or human review, you can turn off Gemini Apps Activity. This does not delete past data. As with any AI assume any inputs or outputs may become public or used for training.

	Gemini is usable within Google Workspace. According to their policy it will not share or train on input or output of emails, documents, or otherwise unless you decide to allow that.

	Other interesting features include:

	- NotebookLM: Process text, PDFs, Google Docs, websites, and more into summaries that include a podcast-like audio conversation about the content
	- [Sec-Gemini](https://security.googleblog.com/2025/04/google-launches-sec-gemini-v1-new.html) is built to augment SOC workflows with Mandiant and OSV data

??? example ":fontawesome-brands-openai: OpenAI"

	Possibly the most popular general-use AI. It's capable of text and audio conversation, coding, image and video generation and editing. There's also web search, deep research, and scheduled tasks.

	- <https://openai.com/>
	- <https://chatgpt.com/>
	- <https://sora.com/>

	If you don't want your input and output to be used for training or shared to the explore feed in Sora, you can turn this off in the settings of both ChatGPT and Sora, where they're on by default. As with any AI assume any inputs or outputs may become public or used for training.

	[**Codex**](https://openai.com/codex/)

	Codex (CLI) is the local agent utility for working on code. It has capabilities comparable to Claude Code with similar syntax and sandboxing. More details need to be added to this note once this is tested.

??? example ":simple-perplexity: Perplexity"

	When asked to describe what makes it stand out from alternatives like ChatGPT or Gemini:

	> Perplexity stands out mainly by being an answer engine first, and a chat model interface second. The core focus is fast, sourced answers that stay tightly grounded in the web, instead of long, speculative chats.

	What also makes it unique is its access to all of the current and popular models to handle your query, image and video generation, as well as voice chat.

	- <https://www.perplexity.ai>
	- [BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents](https://research.perplexity.ai/articles/browsesafe)
	- [Mitigating Prompt Injections in Comet](https://www.perplexity.ai/hub/blog/mitigating-prompt-injection-in-comet)

??? example ":simple-anthropic: Anthropic"

	> Hybrid reasoning model that pushes the frontier for coding and AI agents.

	- <https://www.anthropic.com/>
	- <https://claude.ai/>
	- <https://code.claude.com/docs>
	- <https://github.com/anthropics>

	:simple-claude: Claude is Anthropic's Chat and reasoning model. Think of this as OpenAI's ChatGPT, it's even similar in functionality. It differs though, in focus. It cannot generate images and video, the audio and voice conversation modes are less natural, but where Claude is best is at coding, technical tasks, agentic workflows, and integrating with how you develop and engineer things. Comparing Opus 4.5 to GPT 5.2, Claude feels more purpose built for those tasks, where GPT feels more like it's covering all bases.

	There are a lot of tips and tricks to workflows with Claude, depending on how you're using it and what the goal is. These will be added here over time as they're tested and reviewed.


### :octicons-tools-16: Tools

??? example "ollama"

	> Get up and running with Llama 3.3, DeepSeek-R1, Phi-4, Gemma 3, Mistral Small 3.1 and other large language models.

	- <https://github.com/ollama/ollama>
	- <https://ollama.com/>
	- [Documentation](https://github.com/ollama/ollama/tree/main/docs)

	ollama was showcased in [Keeping Things Local - Making Your Own Private LLM w/ Bronwen Aker](https://www.youtube.com/watch?v=DbzkJRl_xnk). It's incredibly easy to get started, and have a local LLM running without a ton of resources.

	Think of ollama as a CLI frontend with access to a repo of vetted LLM's. This is different from Hugging Face, which is not a frontend, but is more like GitHub (the wild west).

	Essentially, you can download and run models, customize them fairly quickly and easily using files similar to [Daniel Miessler's fabric patterns](https://github.com/danielmiessler/fabric/tree/main/patterns), and through RAG (retrieval-augmented generation) contextualize them around a local set of files or data.

	All of this was learned from Bronwen's presentation.

??? quote "Keeping Things Local - Making Your Own Private LLM w/ Bronwen Aker"

	- <https://www.youtube.com/watch?v=DbzkJRl_xnk>
	- [Slides](https://www.blackhillsinfosec.com/wp-content/uploads/2025/04/SLIDES_Keeping-Things-Local-BHIS-webcast-2025.04.03.pdf)

	This is a full walkthrough of how to do this yourself, put together by Bronwen over at [BHIS](https://www.blackhillsinfosec.com/blog/). It's straight forward and easy to understand if you're looking to get started with local LLM's.

	- ollama is essentially a frontend to interface with and retrieve vetted LLM's
	- Hugging Face is more like GitHub, and not every model is vetted, however official models from trusted sources are available there as well
	- The resource requirements aren't high, WSL can run these too since Windows passes the GPU through
	- It's easy to customize a model
	- RAG (retrieval-augmented generation) is the process of referencing documents and data without re-training a model (which is expensive and hard)

??? example "fabric"

	> fabric is an open-source framework for augmenting humans using AI. It provides a modular framework for solving specific problems using a crowdsourced set of AI prompts that can be used anywhere.

	- <https://github.com/danielmiessler/fabric>
	- [Patterns](https://github.com/danielmiessler/fabric/tree/main/patterns)

	The pattern files are raw markdown that provide context to each query you make.

	The [Keeping Things Local - Making Your Own Private LLM w/ Bronwen Aker](https://www.youtube.com/watch?v=DbzkJRl_xnk) demo was a reminder of this. It works not only with external API-based services, but also local LLM's.

??? example "Cloudflare: AI Labyrinth"

	> ...we decided to use a new offensive tool in the bot creator's toolset that we haven't really seen used defensively: AI-generated content. When we detect unauthorized crawling, rather than blocking the request, we will link to a series of AI-generated pages that are convincing enough to entice a crawler to traverse them. But while real looking, this content is not actually the content of the site we are protecting, so the crawler wastes time and resources.
	>
	> As an added benefit, AI Labyrinth also acts as a next-generation honeypot. No real human would go four links deep into a maze of AI-generated nonsense. Any visitor that does is very likely to be a bot, so this gives us a brand-new tool to identify and fingerprint bad bots, which we add to our list of known bad actors. Here's how we do it...

	- <https://blog.cloudflare.com/ai-labyrinth/>

??? example "E2B"

	> E2B is an open-source infrastructure that allows you to run AI-generated code in secure isolated sandboxes in the cloud. To start and control sandboxes, use our JavaScript SDK or Python SDK.

	> Each sandbox is powered by Firecracker, a microVM made to run untrusted workflows.

	- <https://e2b.dev/>
	- <https://e2b.dev/docs>
	- <https://github.com/e2b-dev>
	- [Quick-Start](https://github.com/e2b-dev/E2B?tab=readme-ov-file#run-your-first-sandbox)

	Their [GitHub README is effectively a quick-start guide](https://github.com/e2b-dev/E2B?tab=readme-ov-file#run-your-first-sandbox). Additional details are available in their [docs](https://e2b.dev/docs).

	Suggested by [yroc92](https://github.com/yroc92) for AI agent and CLI workflows.

??? example ":simple-n8n: n8n"

	> Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.

	- <https://n8n.io/>
	- <https://github.com/n8n-io/n8n>
	- <https://docs.n8n.io/>
	- <https://docs.n8n.io/hosting/> self-hosting options (Docker, npm, cloud)

	> **Key Capabilities**
	>
	> - **Code When You Need It**: Write JavaScript/Python, add npm packages, or use the visual interface
	> - **AI-Native Platform**: Build AI agent workflows based on LangChain with your own data and models
	> - **Full Control**: Self-host with our fair-code license or use our cloud offering
	> - **Enterprise-Ready**: Advanced permissions, SSO, and air-gapped deployments
	> - **Active Community**: 400+ integrations and 900+ ready-to-use templates


	**Generating n8n Workflows with AI**

	n8n workflows are plain JSON. This means LLMs may be able to generate, modify, and explain them directly. This still needs reviewed and tested.


### :octicons-gear-16: Harnesses

!!! abstract "[**Test Harness Basics**](https://www.anthropic.com/engineering/harness-design-long-running-apps)"

	The test harness is a mechanism for guiding agent workflows without intervention. Interactive planning, scoping, and human-in-the-loop phases all happen before implementing a test harness, usually in Claude Code or the web UI. How you design and build a test harness determines how successful it is.

	A few points to try and summarize it:

	- How are you handling the plan, build, and QA phases?
	- Clearly defining success and failure states
	- When and how to manually review the status or results
	- What capabilities and limitations are present at each phase

	Practically, and as models change and grow, this can mean one or more of the following:

	- Using separate agents to verify other agent's work (reduces bias and context anxiety)
	- Narrowly scoping the agent's capabilities
		- Access to up to two of the following at any time: secrets, code execution, untrusted input
		- This is known as Meta's ["rule of two"](https://ai.meta.com/blog/practical-ai-agent-security/)
	- Cost savings via caching, detailed planning, saving your state in some way, and directions

	Ways to begin implementing a test harness in your work:

	- Write a strong `AGENTS.md`
	- Think of how to save the agent's state, as context and caching grows (for example a `STATE.md` that summarizes progress)
	- Think of how and when to `/clear` the context window as it fills (Claude Code)
	- [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action), a general-purpose Claude Code action for GitHub PRs and issues
		- Quick-start via `claude` and run `/install-github-app`, only works with an Anthropic Console account
		- For AWS Bedrock, Google Vertex AI, or Microsoft Foundry setup, see [docs/cloud-providers.md](https://github.com/anthropics/claude-code-action/blob/main/docs/cloud-providers.md) (Recommended: AWS Bedrock OIDC)
		- ==**NEVER allow `@claude` to trigger on a PR from someone who isn't a project maintainer, or other untrusted input**==
	- [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review)
		- "An AI-powered security review GitHub Action using Claude to analyze code changes for security vulnerabilities."
		- [Automate security reviews with Claude Code](https://claude.com/blog/automate-security-reviews-with-claude-code)
		- Claude Code ships a `/security-review` slash command that provides the same security analysis capabilities as the GitHub Action workflow
		- This can also be [customized](https://github.com/anthropics/claude-code-security-review/tree/main?tab=readme-ov-file#customizing-the-command)


#### Claude Code

??? abstract "[**Claude Code**](https://claude.ai/code)"

	For advanced installation with apt, dnf, or binary integrity checking, see the [advanced installation options](https://code.claude.com/docs/en/setup#advanced-installation-options).

	```
	pub   rsa4096/0xBAA929FF1A7ECACE 2026-03-30 [SCE]
		Key fingerprint = 31DD DE24 DDFA B679 F42D  7BD2 BAA9 29FF 1A7E CACE
	uid                   [ unknown] Anthropic Claude Code Release Signing <security@anthropic.com>

	```

	- <https://code.claude.com/docs/en/security>
	- <https://code.claude.com/docs/en/devcontainer>

	This is the CLI utility for Claude. It requires at least a Pro subscription, and is easy to install. Once it's available locally, simply run `claude` in any directory. It will have read/write access to everything in that directory and below, and general read access to most files on the system your user context does. Reviewing the security and safety documentation shows Claude various mechanisms in place to attempt to prevent things from going wrong, but **it's highly recommended to use this tool within a VM, or isolated instance that you can easily spin down and rebuild**.

	[`/cost` and `/usage`](https://platform.claude.com/docs/en/about-claude/pricing)

	Using Claude Code brings two questions to mind:

	- Does it make more sense to use the API cost-wise?
	- Does it make more sense to use the API security-wise?

	Authenticating to Claude Code via a Pro subscription where you have other conversations and data tied to your Claude account does not actually expose the account history, artifacts, or projects to the Claude Code session. You can even auth with a code and never login through a browser on the machine running Claude Code (avoids any session cookie from being created on that machine). This is what's accessible:

	| Permission | Risk |
	|---|---|
	| `user:inference` | Burn your quota/spend running prompts as you. |
	| `user:mcp_servers` | Pivot into whatever MCP connectors you've wired up (Notion, Linear, Gmail, Slack, etc.) the crown jewel here. |
	| `user:sessions:claude_code` | Control/read active Claude Code sessions, potentially the other highest blast radius. |
	| `user:profile` / `user:file_upload` | Profile info and file upload, not full account data export. |

	You can also check `/artifacts` and `/memory` in a Claude Code session auth'd into your subscription, to confirm it has no reach into your web chats.

	For those reasons, depending on your threat model you could try one of these paths (the sandbox options are a separate conversation below):

	- Use a subscription account without MCP / connectors enabled, only on projects you trust. Low to moderate risk with web search.
	- An API account or a separate agent / platform subscription is necessary if you're working on fully untrusted code or doing malware analysis.

	[**Anthropic Console Account**](https://platform.claude.com/docs/en/get-started)

	This is similar to how OpenAI separates their subscription-based and API-based usage. You can easily logout and login to Claude Code via the Anthropic Console the same way you're able to authenticate using your regular Claude subscription.

	**Claude Code Workspaces & Auth Methods**

	This will need review. It seems interactive Claude Code sessions force OAuth at the org level, meaning a compromised session has full control and access to the org's Anthropic account. Using Claude headlessly, or through a separate identity and service provider (like AWS Bedrock) allows further narrowing of the identity scope, and is almost exclusively for agent workflows. Claude Code interactive sessions are still human-in-the-loop workflows, leading up to agent (headless) workflows. `claude --bare` appears to be the argument used when authenticating entirely over API.

	```
	Claude Code CLI
	+---+ auth route (mutually exclusive)
		|--- OAuth -> Anthropic Console account, org-level, interactive only
		|--- ANTHROPIC_API_KEY -> direct API, workspace-scoped, works headless
		+--- CLAUDE_CODE_USE_BEDROCK=1 -> IAM role, your scope boundary, works headless
	```

	---

	**Workflow Lifecycle**

	The [Claude code best-practices doc](https://code.claude.com/docs/en/best-practices) details this. This is the way I interpret it for cost and usage.

	1. Concepting and planning in the web UI via subscription (best cost-savings)
	2. Deploying the plans and developing at scale with Claude Code
	3. Implementing a test harness for any long-running, continuous tasks

	***TIP**: You may never need more than `1.` for what you're working on, and you may need to fall back to `1.` if you'd like to change how `3.` is working.*

??? note "Remote Controlling Sessions"

	It seems now you need to run `claude remote-control` from a host where you want to remotely monitor and control any workloads or other local sessions.

	Keys exist to scope this per-machine, so an untrusted workload on another machine cannot reach over into a more trusted machine and affect their sessions.

	See <https://code.claude.com/docs/en/remote-control> for update-to-date requirements and details.

??? warning "`model` Does Not Reload Mid-Session"

	Most keys reload on file save mid-session. `model` is read once at session start - change it with `/model` or restart.

??? danger "ENV vs `settings.json`"

	**Environment variables beat `settings.json`** for some keys. `effortLevel: "high"` is ignored if `CLAUDE_CODE_EFFORT_LEVEL` is set in the shell environment. Check `~/.bashrc`, `~/.zshrc`, and `/etc/environment` on the harness VM after bootstrap.

??? danger "apply-seccomp, Nested userns, and CAP_SYS_ADMIN"

	If you're hitting this error even after applying the suggested exception for [`/etc/apparmor.d/bwrap`](https://code.claude.com/docs/en/sandboxing#ubuntu-24-04-and-later-allow-bubblewrap-to-create-user-namespaces), two things can make it appear as though the sandbox is broken:

	- An error or invalid key in your `managed-settings.json`.
	- You need to reboot, or run `sudo apparmor_parser -r /etc/apparmor.d/bwrap`, not just reload the apparmor service.

??? danger "CVE-2026-21852"

	> A vulnerability in Claude Code's project-load flow allowed malicious repositories to exfiltrate data including Anthropic API keys before users confirmed trust. If a user started Claude Code in an attacker-controlled repository, and the repository included a settings file that set ANTHROPIC_BASE_URL to an attacker-controlled endpoint, Claude Code would issue API requests before showing the trust prompt, including potentially leaking the user's API keys.

	- <https://github.com/anthropics/claude-code/security/advisories/GHSA-jh7p-qr78-84p7>
	- <https://nvd.nist.gov/vuln/detail/cve-2026-21852>

### :material-lightning-bolt-circle: Attacks

??? danger "The Policy Puppetry Attack"

	> The attacks in this blog leverage the Policy Puppetry Attack, a novel prompt attack technique created by HiddenLayer researchers. By reformulating prompts to look like one of a few types of policy files, such as XML, INI, or JSON, an LLM can be tricked into subverting alignments or instructions. As a result, attackers can easily bypass system prompts and any safety alignments trained into the models. Instructions do not need to be in any particular policy language. However, the prompt must be written in a way that the target LLM can interpret as policy. To further improve the attack's strength, extra sections that control output format and/or override specific instructions given to the LLM in its system prompt can be added.

	- <https://hiddenlayer.com/innovation-hub/novel-universal-bypass-for-all-major-llms/>

	Discovered on <https://securityweekly.com/swn-471>.


??? danger "HashJack"

	- [HashJack Research](https://www.catonetworks.com/blog/cato-ctrl-hashjack-first-known-indirect-prompt-injection/)
	- [HashJack LinkedIn Article](https://www.linkedin.com/pulse/hashjack-why-ai-browser-attack-unlike-anything-weve-simonovich--1jybf)

	Discovered on [SWN#534](https://securityweekly.com/swn-534), this is a new attack vector detailed by Vitaly Simonovich.

	> HashJack functions based on a unique principle. Rather than concealing malicious prompts within webpage content or exploiting parsing vulnerabilities, it leverages the URL fragment. The section after the # symbol. This distinction is what fundamentally sets it apart.

	The attack was demonstrated on Perplexity's Comet, Copilot for Edge, and Gemini for Chrome.

	- The URL fragment after the `#` never leaves the client, meaning it's never logged by the server or IDS
	- Requires no compromise of the target website
	- Does not trip any existing web filtering technologies
	- Targets the agents themselves if they interpret the instructions
	- Almost always done via user following a link, so it can appear more "trusted"

	Responses:

	- Gemini: Intended behavior, not a vulnerability
	- Copilot: Fix applied
	- Comet: Fix applied


## Training & Certifications

??? tip "Antisyphon Training"

	> Antisyphon Infosec Training is here to disrupt the traditional training industry by providing high-quality and cutting-edge education to everyone, regardless of their financial position. We offer students the opportunity to learn skills, practice what is taught and engage with their community, in a fun and inclusive way.

	The pay-what-you-can courses are excellent starters, and the dedicated courses are worth pursuing too depending on your focus.

	- <https://www.antisyphontraining.com/>
	- [Pay-what-you-can](https://www.antisyphontraining.com/pay-what-you-can/)


## :fontawesome-solid-book-atlas: Blogs & Authors

??? quote "Daniel Miessler"

	> Building AI that upgrades humans.

	- <https://danielmiessler.com/>
	- <https://github.com/danielmiessler/fabric>
	- <https://github.com/danielmiessler/SecLists>

??? quote "tcm-sec (TheCyberMentor)"

	Training, tutorials, and all things infosec.

	- <https://www.youtube.com/c/TheCyberMentor>
	- <https://github.com/TCM-Course-Resources>

??? quote "Husky Hacks"

	- <https://github.com/HuskyHacks>
	- <https://notes.huskyhacks.dev/notes>

??? quote "OA Labs"

	Malware analysis and reverse engineering.

	- <https://www.twitch.tv/oalabslive>
	- <https://github.com/OALabs>
	- <https://www.unpac.me/#/> (automated unpacking service)

??? quote "Malware Unicorn"

	- <https://github.com/malware-unicorn>
	- <https://malwareunicorn.org/#/>

??? quote "maldev-for-dummies"

	A malware development course.

	- <https://github.com/chvancooten/maldev-for-dummies>

??? quote "Josh Stroschein (CyberYeti)"

	Malware analysis and reverse engineering.

	- <https://github.com/jstrosch>
	- <https://www.youtube.com/@jstrosch>

??? quote "S1REN"

	- <https://sirensecurity.io/blog/linux-privilege-escalation-resources/>
	- <https://sirensecurity.io/blog/windows-privilege-escalation-resources/>

??? quote "13Cubed (Richard Davis DFIR)"

	- <https://www.youtube.com/c/13cubed/featured>
	- <https://www.13cubed.com/>
	- <https://github.com/13Cubed>

??? quote "Hal Pomeranz"

	- <https://github.com/halpomeranz>
	- <https://righteousit.com/author/halpomeranz/> (Blog)
	- <https://archive.org/search?query=creator%3A%22Hal+Pomeranz%22> (Training materials released on archive.org)
	- [Hiding Linux Processes with Bind Mounts](https://righteousit.com/2024/07/24/hiding-linux-processes-with-bind-mounts/)
	- [Systemd Timers](https://righteousit.com/2024/05/05/systemd-timers/)

??? quote "IppSec"

	- <https://www.youtube.com/c/ippsec/>
	- <https://ippsec.rocks> (YouTube video topic search)

??? quote "Security Weekly"

	AKA Paul's Security Weekly.

	- <https://securityweekly.com/>

??? quote "SANS"

	The [ISC Daily StormCast](https://isc.sans.edu/podcast.html) is a great way to digest daily news with links to tools and sources.

	- <https://isc.sans.edu/>

??? quote "NSA"

	National Security Agency.

	- <https://www.nsa.gov/news-features/>
	- <https://github.com/nsacyber/>
	- <https://github.com/nsacyber/Hardware-and-Firmware-Security-Guidance>

??? quote "Schneier"

	Bruce Schneier's security blog is a great way to digest daily news with links to research and sources.

	- <https://www.schneier.com/>

??? quote "Reversing Labs"

	- [Malicious ML models discovered on Hugging Face platform](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face)

??? quote "p0dalirius"

	Security researcher and author of a number of very popular pentesting tools.

	- <https://github.com/p0dalirius>

??? quote "mobile-hacker"

	Discovered on [Paul's Security Weekly #864](https://securityweekly.com/psw-864). mobile-hacker's tutorials have excellent DIY guides for on-the-go projects using Raspberry Pi's, Android, and more.

	- [Portable Kali on Raspberry Pi with Touchscreen](https://www.mobile-hacker.com/2025/02/26/building-a-portable-kali-box-with-raspberry-pi-and-touchscreen/)

??? quote "AI for Humans"

	Randomly discovered while looking for shows to cover AI news. This is a comedy show that packs a lot of the weekly news into an hour with links to tools and examples.

	- <https://www.aiforhumans.show/>

??? quote "GossiTheDog (Kevin Beaumont)"

	GossiTheDog is a security researcher, often sharing practical advice on current topics.

	- <https://github.com/GossiTheDog>
	- <https://doublepulsar.com/>
	- <https://cyberplace.social/@GossiTheDog>

	---

	[**Targeted Notepad++ Update Hijacks**](https://doublepulsar.com/small-numbers-of-notepad-users-reporting-security-woes-371d7a3fd2d9)

	This story was a recent example (as of 2025) of why it's important to understand your update / patch / and even install / deployment processes. Applications with extensions that have their own update process make this even trickier. Often times standalone applications that are not part of a package management system all have their own versions of updating and signature verification. This does not make package managers immune to supply chain or similar attacks, but it does narrow the attack surface in this comparison.

	I tend to think about the lengths that many projects go to, to ensure the integrity of the data or packages. [APT](https://wiki.debian.org/SecureApt) and [RPM](https://www.redhat.com/en/blog/rpm-gpg-verify-packages) are examples of package managers, those links detail their validation mechanisms. [Ubuntu](https://ubuntu.com/tutorials/how-to-verify-ubuntu#1-overview), [SOPS](https://github.com/getsops/sops/releases), [OpenBSD](https://www.openbsd.org/faq/faq4.html#Download), and [CoreBoot](https://www.coreboot.org/downloads.html) all have descriptions on how to do this manually. It becomes apparent why this is all necessary if you use the attack vectors in that article as a reference. TLS and your operating system's certificate store also do some heavy lifting, but aren't as immune to mitm attacks, phishing, or malvertising as the methods APT and RPM use when you don't stray outside of those packages known by the package manager. When you must install software that isn't maintained by a package manager, you'll likely want to replicate what package managers do, only manually. There's really no silver bullet here, but the awareness and vigilence will go a long way.

??? quote "Mishaal Khan"

	First discovered back on the Privacy, Security, and OSINT show, now that the show has concluded Mishaal seems to be carrying that torch with the pentester background applied to OSINT. Follow any Antisyphon webcasts or courses and Mastodon updates for OSINT tips and tricks.

	- <https://infosec.exchange/@mishaal>
	- <https://www.antisyphontraining.com/instructor/mishaal-khan/>
