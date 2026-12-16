# CK-PLM Wiki

![License](https://img.shields.io/badge/License-Apache%202.0-blue)
![Version](https://img.shields.io/badge/version-v0.5.0-brightgreen)
![Status](https://img.shields.io/badge/status-production--ready-success)

**The first open-source PLM platform in China** — Apache 2.0, built for discrete manufacturing.

CK-PLM brings version control, BOM, lifecycle, engineering documents, ECAD and mechanical CAD integration into **one object system and one approval chain**.

> **Try it in two minutes:** [plm.ckai-tech.group](http://plm.ckai-tech.group/) — register a tenant, nothing to install.

---

## Start here

| I want to… | Go to |
|---|---|
| Try CK-PLM without installing | **[Live demo](http://plm.ckai-tech.group/)** |
| See what the platform does | [README](https://github.com/kiweenhu/ck-plm) |
| Install it myself | [Install guide](http://ckai-tech.group/docs/ck-plm-install.html) |
| Read what changed | [CHANGELOG](https://github.com/kiweenhu/ck-plm/blob/master/CHANGELOG.md) |
| Get the source (platform — not plugins) | [GitHub](https://github.com/kiweenhu/ck-plm) · [Gitee](https://gitee.com/ck-plm/ck-plm) |
| Ask, report a bug, request a feature | [Issues](https://github.com/kiweenhu/ck-plm/issues) · [Community](https://ckai-tech.group) |

---

## Wiki pages

### CAD integration plugins

> ⚠️ **License boundary** — the CK-PLM **platform** is open source (Apache 2.0); the **CAD integration plugins are not**.
> Plugin code and install media live on neither GitHub nor Gitee. **The only channel** to obtain a plugin and its license is to contact the community author at [ckai-tech.group](https://ckai-tech.group).

| Page | What's inside |
|---|---|
| **[CK-PLM Creo 5.0 Integration Plugin v1.0.0 — release notes, install media and license application](CK‐PLM-Creo-5.0-Integration-Plugin-v1.0.0-—-release-notes,-install-media-and-license-application)** | v1.0.0 (2026-12-01): 9 commands under Creo's "Common" tab · white-box check-in · checkout with versions · batch STEP conversion · seat validation · how to get the package and apply for a license |
| **[Mechanical CAD Finally Enters the Version Repository](Mechanical-CAD-Finally-Enters-the-Version-Repository:-Our-First-Integration-Tool-Opens-for-Early-Access-Next-Week)** | The early-access announcement: why check-in must be a white box, and what the first integration tool does |

Platform documentation (installation, architecture, release notes) lives in the [main repository](https://github.com/kiweenhu/ck-plm).

---

## What CK-PLM covers

| Area | Capabilities |
|---|---|
| **Product data** | Master → View → Iteration → BOM four-layer version control · lifecycle state machine · soft types + IBA · classification · multi-view BOM with diff, snapshots and cost roll-up · alternate parts & MPN |
| **Engineering collaboration** | ECR / ECN / change tasks / technical review / component qualification · Flowable 7 workflow + in-house visual designer · methodology templates (Gate / Deliverable / Review / Rule / Metric / Dashboard) |
| **Design integration** | 3D lightweighting (CK-CADForge, STEP → GLB) · 2D drawings (CK-DrawingForge) · ECAD (OrCAD schematics under version control, PCBA assembly sync, online viewing) · tool integration config (Creo 5.0 / OrCAD 17.x) |
| **Platform** | Multi-tenant IAM · numbering rules · global search · universal resource library · external system integration · license management · industry packs |

---

## Why it's different

The team brings over a decade of implementation and architecture experience with mainstream international PLM platforms — and has **led a team through the full 0-to-1 cycle of a domestic PLM replacement, from first release to production cut-over at OEM sites**.

This is not a feature-list clone: in the four-layer version model, **View is a first-class level** — design and manufacturing views evolve independently instead of duplicating iterations per view.

---

## 中文读者

CK-PLM 是由**深圳乘恺科技有限公司**发起并开源的国产 PLM 平台（Apache 2.0），面向离散制造业，v0.5.0 可直接用于生产环境。

- 中文介绍与安装：[README](https://github.com/kiweenhu/ck-plm/blob/master/README.md)
- 在线体验：[plm.ckai-tech.group](http://plm.ckai-tech.group/)
- 社区：[ckai-tech.group](https://ckai-tech.group)

> ⚠️ **License 边界**：平台开源；**CAD 集成插件不开源**，代码与安装介质不在 GitHub / Gitee。插件与授权的唯一获取渠道是社区 [ckai-tech.group](https://ckai-tech.group) 联系作者。

---

*Found an error or want a page added? Open an [issue](https://github.com/kiweenhu/ck-plm/issues) or post in the [community](https://ckai-tech.group).*
