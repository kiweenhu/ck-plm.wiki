## Before we start

A few days ago we published an early-access invite titled "Mechanical CAD finally enters the version repository." It ended on a loose thread: **the packaged installer would have to wait until the early-access round closed.**

It is here now. v1.0.0, built 2026-12-01: installer plus checksum file, with the official documentation published alongside. This post covers three things: **what it does, how to get the package, and how to apply for a license.**

Let us be clear about the boundary up front: **the CK-PLM platform is open source; the CAD integration plugin is not.** The plugin is not distributed with the main repository — neither its code nor its install media live on Gitee or GitHub. There is exactly one channel: contact the community author.

## 1. What this release actually delivers

| Capability | Status | In one line |
|---|---|---|
| Creo 5.0 menu integration | Delivered | 9 commands under the "Common" tab; no more tab-switching to a browser |
| White-box check-in | Delivered | Status per component from the assembly tree; 8 steps, each with four visible states |
| Check-out with versions | Delivered | Version number and workspace path included; open straight from Creo |
| Reference standard / common parts | Delivered | Ownership resolved at check-in; reuse relations recorded in PLM |
| Batch STEP conversion | Delivered | Clean up legacy models; export neutral format for server-side lightweighting |
| License seat validation | Delivered | Acquire at startup, renew before use, release on logout; blocked early when seats run out |
| Other CAD kernels | Not scheduled | Creo 5.0 x64 only for now |

<img width="1466" height="791" alt="image" src="https://github.com/user-attachments/assets/08e716f6-05be-483b-b683-6eb7ecd10f17" />

*Register Server, Check In / Check Out, Reference Standard Parts — all under Creo's "Common" tab. Engineers never leave the CAD window*

## 2. Why check-in has to be a white box

The earlier invite made one argument; let us close it out here. In most CAD–PLM integrations, check-in is a black-box button: click, wait, get "success." What was uploaded and what was skipped is invisible to the engineer.

In real projects that produces three kinds of trouble: **silent omissions** (a component is missing and nobody notices until three days later), **silent over-uploads** (hundreds of parts pushed again and version numbers inflate), and **wrong verdicts with no explanation** (you changed something and it says unmodified; you changed nothing and it says modified).

So this release splits check-in into two layers of white box.

**Layer one: what gets checked in is laid out in front of you.** Every component in the current Creo session's assembly tree is evaluated individually — "referenced" parts are not packaged (used only to rebuild structure), "unmodified" parts match on fingerprint and are skipped, only "modified" parts get packaged. Files produced by Creo Backup have rewritten metadata and distorted fingerprints; those are treated as unmodified with the reason stated in the UI. **We would rather admit "this verdict is unreliable" than pretend to know.**

**Layer two: what the plugin and the server are doing is on the table too.** The 8 steps each carry four states — waiting / running / done / failed — so whichever step goes red is the one to investigate. The receipt is not a bare "success" but "saved N model objects, built M assembly relations, submitted K lightweighting jobs."

Step 7 (server-side storage and conversion) is deliberately shown in the UI, so nobody has to guess whether the job is stuck on upload or stuck on conversion.

## 3. How to get the install media

The v1.0.0 install media is two files:

| File | Description |
|---|---|
| `CKPLM-Creo5-1.0.0.zip` | Full install media, 9.3 MB |
| `CKPLM-Creo5-1.0.0.sha256.txt` | Checksum file |

The ZIP contains: `install.bat` (installer), `protk.dat` (registry template), `ckplm.ini` (config template), the full illustrated guide, plus the main DLL and the Qt runtime under `bin/`.

> **How to get it: contact the community author — that is the only channel.** The CAD integration plugin is not an open-source component: the package is not in a public repository, there is no public download, and there are no mirrors. Reach the author through the community (`ckai-tech.group`), describe your use case and assembly scale, and media is issued in application order once approved. After receiving it, verify against the `sha256.txt` first, then unzip. Do not take a DLL from a third party.

## 4. How licensing works

The plugin performs **server-side seat validation** for capabilities like check-in, check-out, reference, and batch STEP conversion. It cannot be bypassed by flipping a local flag:

- A seat is acquired at startup, renewed before use, and released on logout or when Creo exits
- When seats are exhausted, commands still respond but report "please expand your License" and stop before doing any work — **you never upload half an assembly and only then discover you are not licensed**
- If an isolated network blocks the seat request, the log records it clearly and the local token is not wiped; log in again once the network is back

> **How to apply**: apply together with the install package, stating your use case and expected concurrent users. A license is bound to an experience-environment account — register a tenant at `plm.ckai-tech.group/login` first, then request the plugin seat. Both steps are required.

## 5. Three steps to install

1. **Unzip to a path that is pure ASCII with no spaces**, e.g. `D:\CKPLM\Creo5`. Do not use a network drive; non-ASCII or spaces in the path will make registration fail.
2. **Double-click `install.bat`.** The script rewrites `protk.dat` with the real paths; if it detects Creo 5.0, it also offers to write `config.pro`, which makes the plugin load automatically at startup.
3. **Configure `ckplm.ini`.** On first run only `[server] base_url` needs changing (use `http://plm.ckai-tech.group` for the experience environment), and the file must be saved as ANSI/GBK. The token is written automatically to `[auth] token` after login; clearing it is equivalent to logging out.

Then start Creo and drag the commands onto the "Common" tab: File → Options → Customize Ribbon, choose `TOOLKIT Commands` on the left, add the 9 CK-PLM commands, save the auxiliary application user interface, restart Creo, and click "Register Server" to log in.

For the illustrated walkthrough, see *CK-PLM Creo 5.0 Integration Plugin · Installation and User Guide* inside the package; a copy is also available in the community site's documentation center.

<img width="903" height="666" alt="image" src="https://github.com/user-attachments/assets/62e841b7-3756-48d9-b876-f05ac937589f" />

*Batch STEP conversion: for organizing legacy models, exporting a neutral format for server-side lightweighting*

## Closing

Between the invite and this release lies the distance between "it can be demoed" and "it can be installed and used." This version closes that gap: package, checksum, licensing, documentation, troubleshooting — all in place.

CK-PLM is the first open-source PLM in China, Apache 2.0, with all code on Gitee and GitHub. The Creo integration plugin is a separately released closed-source component and is not in those repositories — **the only way to get it is to find the author in the community.** This is our first step in the mechanical CAD direction; more CAD kernels will follow, but we want to get this one solid first.

- Try it online: `plm.ckai-tech.group/login` (register a tenant and go)
- Community: `ckai-tech.group` (**the only entry point for the install package and license seats**)
- Platform repositories (**plugin not included**): `gitee.com/ck-plm/ck-plm` / `github.com/kiweenhu/ck-plm`

If your models are still stuck in the "engineer exports a table, structure engineer retypes it" loop, come and try it — **and by all means come and complain with a real assembly**: which step feels awkward is far more useful to us than praise.