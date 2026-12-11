<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img alt="João Pedro Mota — ISP Network Architect · Rust &amp; AI Systems Engineer" src="assets/header-dark.svg" width="100%" />
  </picture>

  <br />
  <br />

  <p>
    <a href="https://github.com/Mistertelecom">
      <img alt="GitHub @Mistertelecom" src="https://img.shields.io/badge/GitHub-@Mistertelecom-181717?style=flat-square&logo=github" />
    </a>
    <a href="https://github.com/Mistertelecom/zerith/releases">
      <img alt="Zerith Latest Release" src="https://img.shields.io/github/v/release/Mistertelecom/zerith?label=Zerith&style=flat-square&color=0ea5e9" />
    </a>
    <a href="https://github.com/Mistertelecom/zerith/actions/workflows/zerith.yml">
      <img alt="Zerith CI Status" src="https://github.com/Mistertelecom/zerith/actions/workflows/zerith.yml/badge.svg" />
    </a>
    <a href="https://github.com/Mistertelecom?tab=followers">
      <img alt="GitHub Followers" src="https://img.shields.io/github/followers/Mistertelecom?style=flat-square&color=1f2937" />
    </a>
  </p>
</div>

I am an **ISP Network Architect** and **Rust / Full-Stack Systems Engineer** based in Brazil.  
My work bridges carrier-grade telecommunications operations (**BGP, OSPF, MPLS/EVPN, CGNAT, FTTH GPON/XGS-PON**) with high-performance software architecture — replacing brittle script glue and bloated runtimes with deterministic, memory-lean tools written in **Rust**.

---

### Flagship Project — [Zerith](https://github.com/Mistertelecom/zerith)

*Native 15-crate Rust AI agent harness, 24-bit TrueColor CLI & Tauri 2 desktop workbench.*

<div align="center">
  <a href="https://github.com/Mistertelecom/zerith">
    <img src="https://raw.githubusercontent.com/Mistertelecom/zerith/main/docs/img/chat.png" alt="Zerith Desktop Workbench" width="100%" />
  </a>
</div>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Native Rust &amp; Tauri 2 Workbench</h4>
      15-crate workspace compiled into a single CLI binary and lightweight Tauri 2 desktop app with chronological transcripts, zero background Node/Electron runtimes, and Ed25519 signed self-updates.
    </td>
    <td width="50%" valign="top">
      <h4>4-Arm Hybrid Memory &amp; Living Pages</h4>
      Transactional SQLite (<code>V13</code>) combining FTS5 BM25, pure-Rust <code>pg_trgm</code> trigrams, temporal decay, 1-hop entity graph, and zero-latency Living Memory Pages.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Strict Orchestrator &amp; Visual Workflows</h4>
      Dual Brain/Executor routing, specialist bots (<code>@noc-engineer</code>, <code>@workflow-architect</code>, <code>@finance-analyst</code>), and a 13-block pure-SVG DAG Studio with cron, webhooks, SSH &amp; 8 delivery channels.
    </td>
    <td width="50%" valign="top">
      <h4>Multi-Vendor NetOps &amp; Plugins</h4>
      PTY/ConPTY SSH automation, risk classification &amp; rollback planning, Proxmox VE, FTTH OLTs (Huawei, ZTE, FiberHome, Datacom, Nokia), Zabbix/Prometheus, and Claude Code–compatible plugins.
    </td>
  </tr>
</table>

---

### Selected Work & Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Mistertelecom/ISHARE-FOR-EVE-NG">ISHARE-FOR-EVE-NG</a> <code>Shell</code></h4>
      Automation &amp; <code>ishare2-eve</code> adapter for pulling, normalizing (<code>virtioa.qcow2</code>), and fixing permissions for QEMU/KVM network lab images in EVE-NG.
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Mistertelecom/FIBERHOME_DASHBOARD">FIBERHOME_DASHBOARD</a> <code>Python</code></h4>
      Operational telemetry dashboard built for FiberHome FTTH OLT environments.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Mistertelecom/Isp_manager">Isp_manager</a> <code>TypeScript</code></h4>
      Full-stack ISP management platform (React, Prisma, PostgreSQL) for subscribers, access points, equipment, service orders, and billing.
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Mistertelecom/BACKUPSYS3">BACKUPSYS3</a> &amp; <a href="https://github.com/Mistertelecom/Ymonitor">Ymonitor</a> <code>TypeScript</code></h4>
      Telecom network configuration backup management and operational monitoring tools.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Open-Source AI Ecosystem</h4>
      Active user &amp; contributor across local AI gateways and autonomous agent architectures (<a href="https://github.com/diegosouzapw/OmniRoute">OmniRoute</a>, <a href="https://github.com/NousResearch/hermes-agent">Hermes Agent</a>).
    </td>
    <td width="50%" valign="top">
      <h4>Side Projects</h4>
      <strong>Print3D Custo</strong> (3D printing cost modeling, material tracking &amp; machine efficiency analytics) and <strong>White Silence</strong> (co-op 3D survival horror built with Godot 4).
    </td>
  </tr>
</table>

---

### Engineering & Infrastructure Stack

| Domain | Technologies |
| :--- | :--- |
| **Systems & Apps** | `Rust` · `Go` · `TypeScript` · `Tauri 2` · `React` · `Python` · `C#` · `Bash` · `SQLite (FTS5)` |
| **Core Routing & ISP** | `BGP` · `OSPF` · `MPLS / EVPN` · `CGNAT` · `PPPoE / BNG` · `WireGuard` · `L2TP` · `VLAN / QinQ` |
| **Network Vendors & OLT** | `Cisco IOS-XE / XR` · `Huawei VRP / SmartAX` · `Juniper` · `MikroTik RouterOS` · `ZTE` · `FiberHome` · `Datacom` · `Nokia` · `VSOL` · `Parks` |
| **Infra & Observability** | `Proxmox VE / PBS` · `ZFS` · `Linux` · `Docker` · `Zabbix` · `Grafana` · `Prometheus` |
| **AI & Automation** | `Multi-Agent Orchestration` · `LLM Gateways` · `MCP` · `Agent Skills` · `Visual DAG Workflows` |

---

<div align="center">
  <sub>Built with deterministic systems engineering in mind · <a href="https://github.com/Mistertelecom/zerith">Explore Zerith</a></sub>
</div>
