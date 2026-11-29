## 1. First, a screenshot

This is a new set of menus inside Creo Parametric 5.0 — **register server, configure the local workspace, reference standard and common parts, check in 3D models, check out 3D models** — all living under Creo's "Common" tab. Engineers never have to switch to a browser.

<img width="1380" height="800" alt="image" src="https://github.com/user-attachments/assets/f288bfbe-da8f-4683-9ce1-c9e4e90c8585" />

*Check-out panel: series/model on the left, the "My check-outs" list on the right. You can undo a check-out, download to the workspace, or open the model directly in Creo*

This is not a mockup — it is a **running UI**, with real version numbers, real update states, and real local paths. The check-in side deserves a closer look, so it gets the next section.

---

## 2. Why turn check-in from a black box into a white box

In most CAD–PLM integrations, check-in is a single button: **click "Check In", then wait**. The system decides behind the scenes which files to upload, which to skip, what counts as new and what counts as an overwrite, and finally pops up "Check-in succeeded". What happened in between is invisible to the engineer.

That black box demos well. In real projects it produces three kinds of trouble:

- **Silent omissions**: a component is missing from the assembly and nobody is warned. Days later, someone downstream opens the assembly, finds a hole, and the trail is already cold.
- **Silent over-uploads**: the whole machine — hundreds of parts — gets pushed again. The server fills up with unchanged versions and version numbers inflate for no reason.
- **Wrong verdicts with no explanation**: you did change something and the system says "unmodified"; you did not touch anything and the system says "modified". There is no evidence to check, so you just start over.

So we split this step into two layers of white box.

<img width="1790" height="980" alt="image" src="https://github.com/user-attachments/assets/56a7c555-6eca-4623-9cf0-b73f665041ab" />

*Check-in panel: the process on the left, where every step shows "waiting / running / done / failed"; the assembly tree of the current Creo session on the right, with a state per part — only "modified" parts get packaged, while "referenced" and "unmodified" ones are skipped*

### Layer one: what gets checked in is laid out in front of you

**What needs to be checked in is computed part by part from the assembly tree of the current Creo session.** Every part gets its own state. "Fingerprint" here means a content-derived signature: same content, same fingerprint.

| State | How it is decided | What the system does |
|---|---|---|
| Referenced | Already on the server and not checked out | Not packaged; used only to rebuild the assembly structure |
| Unmodified | Local fingerprint matches the server | Skipped; no new version created |
| Modified | Fingerprints differ, or cannot be compared | Packaged and checked in |

There is one special case: when a local file was produced by Creo Backup, its internal metadata has been rewritten and the fingerprint is distorted. Judging by it blindly would mark untouched parts as "modified" and re-upload them on every single check-in. So we treat such files as unmodified and state the reason in the UI. **We would rather admit "this verdict is unreliable" than pretend to know.**

### Layer two: what the plugin and the server are doing is also on the table

In conventional integrations, the middle of the process is a progress bar that jumps to 100% and says "success"; nobody knows what happened along the way. We broke the whole chain into **8 steps**, each with four states — waiting / running / done / failed — so it is obvious which step went red:

| # | Step | What actually happens here |
|---|---|---|
| 1 | Save model · detect changes | Auto-saves the current Creo model, compares it with the server, and marks each item new / modified / unmodified |
| 2 | Choose owner and check-in targets | Select the series/model the data belongs to, confirm the assembly or part to check in |
| 3 | Extract model information | Collect the assembly structure tree and model parameters, organized as JSON metadata |
| 4 | Generate the STEP exchange model | Export the current assembly/part to STEP neutral format for server-side lightweighting |
| 5 | Package the check-in payload | Native model files + STEP + JSON metadata, bundled into a single ZIP |
| 6 | Upload the check-in package | Send the package to the CK-PLM server |
| 7 | Server storage and conversion | **The server unpacks the archive, creates the engineering data objects, and runs lightweight conversion asynchronously** |
| 8 | Confirm the check-in result | Receive the server's response and confirm success or failure |

Note step 7 — **what the server is doing is spelled out in the UI as well**. Engineers no longer have to guess whether it is stuck on upload or stuck on conversion: whichever step is red is the one whose error you check.

The receipt is not a bare "success" either. It reports: "Saved N model objects for check-in, built M assembly structure relations, submitted K lightweighting jobs."

There is also a case we **deliberately report as a failure**: when several parts are checked in at once and the server fails to create the assembly relations (empty member relations), the UI says "Warning: the server did not build assembly member relations" instead of "check-in succeeded". Files uploaded with a broken structure are more dangerous than an outright failure — downstream sees an empty structure and assumes the assembly simply has no children.

Every step action and exception is written to `ckplm_init.log` in the plugin directory, so troubleshooting does not depend on someone's memory.

**The cost of a white box is a busier UI**: a state column, eight progress steps, tooltips, and confirmations. We think it is a fair trade: check-in is the only door through which data enters PLM. If that door is unclear, every downstream trace rests on "roughly these files, I think".

---

## 3. Which old problem does it solve

With check-in clarified, a more fundamental gap remains: **nobody keeps books between the model and the product structure.**

- Models live on engineers' machines; PLM only holds **an exported BOM and an attachment bundle**
- Which revision changed, who is editing, which assembly the BOM corresponds to — **all kept in people's heads**
- The same part reused across several products, when it changed, who approved it — **not traceable**

This plugin puts those relations into PLM: at check-in it builds part ↔ model links from the assembly tree; at check-out it lists exactly which copy you should take, based on version and lock. People confirm; they do not carry things around.

---

## 4. Where we are today

**Working now**:

- Creo 5.0 menu integration: sign-in / server configuration / local workspace / check-in / check-out / referencing standard and common parts
- Per-part state detection on check-in, driven by the assembly tree (referenced / unmodified / modified), handled in batch
- Check-out with version number, local workspace path, and direct opening in Creo
- Token validation, model check-in, and incremental download endpoints integrated with the CK-PLM backend

**Not done yet, stated plainly**:

- This is our first mechanical CAD integration and currently **supports Creo 5.0 only**; other CAD kernels are not scheduled yet
- Only the source project **`CK-PLM-CreoPlugin`** exists today; a packaged installer will be released after the early-access round closes
- Performance on large assemblies (hundreds of parts) has not been stress-tested yet
- Writing CAD parameter edits back to PLM attributes is not implemented

---

## 5. Early access starts next week — how to join

**Step 1: register an account on the online environment**

Open `plm.ckai-tech.group` and register a tenant. Nothing to install. This is the environment the plugin connects to.

**Step 2: contact the community author for an integration license**

Only the source project `CK-PLM-CreoPlugin` is public; **the plugin license must be requested separately**. Reach the author in the community, describe your use case, and we will allocate early-access slots in application order.

**Step 3: wait for the packaged release**

When the early-access round closes we will provide a packaged plugin. Configure the server address and local workspace in `ckplm.ini` and you are ready to go. If you would rather read the code first, the project structure is already there.

---

## Final word

CK-PLM is the first open-source PLM in China, Apache 2.0, with all code on Gitee and GitHub. This Creo integration is our first step in the mechanical CAD direction — more CAD kernels will follow, but we want to get this one solid first.

- Try it online: `plm.ckai-tech.group/login`
- Repositories: `gitee.com/ck-plm/ck-plm` / `github.com/kiweenhu/ck-plm`
- Community: `ckai-tech.group`
- Plugin project: `CK-PLM-CreoPlugin` (contact the community author)

If your models are still stuck in the "engineer exports a table, structure engineer retypes it" loop, come and try it — **and by all means come and complain with a real assembly**. Which step feels awkward is far more useful to us than praise.