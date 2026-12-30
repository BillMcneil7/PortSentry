<div align="center">

  <br />
  <h1>Local Port Auditor & Process Inspector</h1>
  <p><strong>Zero-dependency CLI tool to inspect listening ports, map active PIDs to executables, and free blocked sockets instantly.</strong></p>

  <p>
    <a href="https://github.com/BillMcneil7/PortSentry/releases/download/v1.0.0/portsentry.ps1">
      <img src="https://shields.io" alt="Download PS1" />
    </a>
    &nbsp;
    <a href="https://github.com/BillMcneil7/PortSentry/releases/download/v1.0.0/portsentry.msi">
      <img src="https://shields.io" alt="Download MSI" />
    </a>
  </p>


</div>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%">
      <strong>🔍 Instant Port-to-Process Mapping</strong><br />
      <sub>Quickly identifies which executable and PID is occupying ports like <code>3000</code>, <code>8080</code>, or <code>5432</code>.</sub>
    </td>
    <td width="50%">
      <strong>⚡ One-Command Port Release</strong><br />
      <sub>Safely terminate stuck dev servers or orphaned background services with <code>--kill-port</code>.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>🎨 Color-Coded Terminal Table</strong><br />
      <sub>Highlights external bindings (<code>0.0.0.0</code>) vs localhost listeners (<code>127.0.0.1</code>) for fast security checks.</sub>
    </td>
    <td width="50%">
      <strong>📊 JSON Export & Automation</strong><br />
      <sub>Use <code>--json</code> to feed active socket telemetry into scripts, dashboards, or security audits.</sub>
    </td>
  </tr>
</table>

---

## 🖥️ Terminal Preview

```text
🛡️ PORTSENTRY CLI v1.0.0
──────────────────────────────────────────────────────────────────────────────────
PROTO    LOCAL ADDRESS          PORT     PID      PROCESS              EXPOSURE
──────────────────────────────────────────────────────────────────────────────────
TCP      127.0.0.1              3000     14820    node.exe             ● LOCAL
TCP      0.0.0.0                8080     9412     python.exe           ▲ PUBLIC
TCP      127.0.0.1              5432     4108     postgres.msi         ● LOCAL
TCP      0.0.0.0                445      4        System               ▲ PUBLIC
──────────────────────────────────────────────────────────────────────────────────
SUMMARY: Active Listeners: 4  |  Local Only: 2  |  Public Interfaces: 2
```

---

## 🚀 Quick Start

**Run via Python, PowerShell, or Windows MSI:**

```bash
# Scan all listening ports
python3 portsentry.py

# Filter by specific port
python3 portsentry.py --port 8080

# Terminate the process holding port 3000
python3 portsentry.py --kill-port 3000

# Windows MSI installed command
portsentry --port 8080

# Standalone PowerShell script
powershell -ExecutionPolicy Bypass -File .\portsentry.ps1 -Port 8080
```

---

## ⚙️ CLI Reference

| Flag | Default | Type | Description |
| :--- | :---: | :---: | :--- |
| `--port` | `all` | `int` | Filter scan results by a specific local port number |
| `--kill-port` | `none` | `int` | Terminate the process currently listening on the given port |
| `--public-only` | `false` | `flag` | Show only ports bound to public interfaces (`0.0.0.0` / `::`) |
| `--json` | `false` | `flag` | Output structured JSON socket data instead of terminal UI |

---

## 📄 License & Security

- Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.
- To report a vulnerability, please review [`SECURITY.md`](SECURITY.md).

<div align="center">
  <br />
  <sub>Engineered for developers & system administrators • Zero external dependencies</sub>
</div>
