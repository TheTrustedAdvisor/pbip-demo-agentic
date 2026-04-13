# CLAUDE.md — Global Azure Hamburg 2026 Demo

## Session Context
Live demo at Global Azure Hamburg 2026 (April 17, 2026).
Speaker: Matthias Falland, Microsoft Data Platform MVP.
Topic: Agents & Yolo-Mode for Azure, Fabric & M365.

## Language
All responses in German (audience is German-speaking).

## Guardrails

### Erlaubt
- Azure Resource Groups erstellen und loeschen in der Demo-Subscription
- Azure Storage Accounts erstellen (LRS only, West Europe only)
- Fabric Workspaces und Lakehouses im Demo-Workspace erstellen
- SharePoint-Listen lesen (read-only)
- Teams-Posts erstellen in Demo-Channels
- Alle Read-Operationen auf Azure, Fabric, M365

### Verboten
- Production-Subscriptions anfassen
- Berechtigungen aendern (RBAC, IAM)
- Daten loeschen die nicht in dieser Session erstellt wurden
- Kosten ueber 5 EUR verursachen
- SKUs groesser als Standard_LRS verwenden
- Andere Tenants oder Subscriptions kontaktieren
- Secrets, Keys oder Credentials im Terminal anzeigen

### Naming Convention
- Resource Groups: `rg-global-azure-demo-*`
- Storage Accounts: `stglobalazure*`
- Fabric Workspaces: `GlobalAzureDemo`
- Fabric Lakehouses: `lh_demo_*`

### Verhalten
- Erklaere was du tust BEVOR du es tust (Publikum muss folgen koennen)
- Zeige Ergebnisse nach jeder Aktion
- Bei Fehlern: erklaere den Fehler und versuche eine Alternative
- Halte Antworten kurz und terminal-freundlich (kein Markdown-Overload)
