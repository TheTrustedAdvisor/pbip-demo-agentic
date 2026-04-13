# Global Azure Hamburg 2026 — Demo Setup

## Session: Getting Started with Agents and Yolo-Mode for Azure, Fabric & M365

Live-Demo bei Global Azure Hamburg, 17. April 2026.
Speaker: Matthias Falland | Microsoft Data Platform MVP

---

## Quick Start

```bash
# 1. Repo klonen
git clone -b global-azure-demo https://github.com/TheTrustedAdvisor/pbip-demo-agentic.git
cd pbip-demo-agentic

# 2. Claude Code starten
claude

# 3. Demo-Steps ausfuehren (einer nach dem anderen)
/project:demo-0-warmup
/project:demo-1-azure-read
/project:demo-2-azure-write
/project:demo-3-fabric-read
/project:demo-4-fabric-lakehouse
/project:demo-5-m365-read
/project:demo-6-crossservice

# 4. Yolo-Mode (--dangerously-skip-permissions)
claude --dangerously-skip-permissions
/project:demo-7-yolo

# 5. Aufraeumen
/project:demo-cleanup
```

---

## Voraussetzungen

| Komponente | Zweck | Check |
|------------|-------|-------|
| Claude Code CLI | Agent Host | `claude --version` |
| Azure CLI | Azure-Zugriff | `az account show` |
| Azure MCP Server | Agent ↔ Azure | `claude mcp list` |
| Fabric MCP Server | Agent ↔ Fabric | `claude mcp list` |
| M365 MCP Server | Agent ↔ M365 | `claude mcp list` |

### MCP Server konfigurieren

```bash
# Azure MCP Server
claude mcp add azure -- npx -y @azure/mcp@latest server start

# Fabric und M365 MCP Server je nach Setup
# Siehe: https://github.com/microsoft/azure-mcp
```

---

## Demo-Flow

| Step | Command | Was passiert | Autonomie-Level |
|------|---------|-------------|-----------------|
| 0 | `/project:demo-0-warmup` | Agent beantwortet Azure-Frage | Level 0: Chatbot |
| 1 | `/project:demo-1-azure-read` | Agent liest Resource Groups | Level 1: Read-only |
| 2 | `/project:demo-2-azure-write` | Agent erstellt RG + Storage | Level 2: Write mit Approval |
| 3 | `/project:demo-3-fabric-read` | Agent liest Fabric Workspaces | Level 1: Read-only |
| 4 | `/project:demo-4-fabric-lakehouse` | Agent baut Lakehouse | Level 2: Write mit Approval |
| 5 | `/project:demo-5-m365-read` | Agent liest SharePoint | Level 1: Read-only |
| 6 | `/project:demo-6-crossservice` | Agent postet in Teams | Level 2: Write mit Approval |
| 7 | `/project:demo-7-yolo` | Agent macht alles allein | Level 4: Yolo-Mode |

---

## Guardrails

Die Datei `.claude/CLAUDE.md` definiert:
- **Erlaubt**: Demo-Ressourcen erstellen, lesen, loeschen
- **Verboten**: Production anfassen, RBAC aendern, Kosten > 5 EUR
- **Naming**: `rg-global-azure-demo-*`, `stglobalazure*`

---

## Backup-Plan

| Problem | Loesung |
|---------|---------|
| Kein Netzwerk | Terminal-Recording (asciinema) abspielen |
| Azure langsam | Skip zu Fabric-Demo |
| MCP-Server down | `az cli` direkt im Terminal |
| Agent macht Fehler | Das IST der Punkt — Realitaet, nicht Hochglanz |

---

## Nach der Session

```bash
/project:demo-cleanup
```

---

_Global Azure Hamburg 2026 | Matthias Falland | MIT License_
