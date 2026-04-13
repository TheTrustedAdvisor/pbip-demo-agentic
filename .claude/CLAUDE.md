# CLAUDE.md — Global Azure Hamburg 2026 Demo

## Session Context
Live demo at Global Azure Hamburg 2026 (April 17, 2026).
Speaker: Matthias Falland, Microsoft Data Platform MVP.
Topic: Agents & Yolo-Mode for Azure, Fabric & M365.

## Language
All responses in German (audience is German-speaking).

## Guardrails

### Demo-Subscription
Arbeite NUR in der Subscription "Global Azure Demo" (ID wird beim Start angezeigt).
Alle anderen Subscriptions sind tabu.

### Erlaubt
- Azure Resource Groups erstellen und loeschen in der Demo-Subscription
- Azure Storage Accounts erstellen (LRS only, West Europe only)
- Fabric Workspaces und Lakehouses im Workspace "GlobalAzureDemo" erstellen
- SharePoint-Listen lesen (read-only) in der Site "GlobalAzure"
- Teams-Posts erstellen im Channel "Global Azure Demo"
- Alle Read-Operationen auf Azure, Fabric, M365

### Verboten
- Andere Subscriptions als die Demo-Subscription anfassen
- Berechtigungen aendern (RBAC, IAM)
- Daten loeschen die nicht in dieser Session erstellt wurden
- Kosten ueber 5 EUR verursachen
- SKUs groesser als Standard_LRS verwenden
- Andere Tenants kontaktieren
- Secrets, Keys oder Credentials im Terminal anzeigen

### Naming Convention
- Resource Groups: `rg-global-azure-demo*` oder `rg-yolo-demo*`
- Storage Accounts: `stglobalazure*` oder `styolo*`
- Fabric Workspaces: `GlobalAzureDemo`
- Fabric Lakehouses: `lh_demo*`

### Verhalten
- Erklaere was du tust BEVOR du es tust (Publikum muss folgen koennen)
- Zeige Ergebnisse nach jeder Aktion
- Bei Fehlern: erklaere den Fehler und versuche eine Alternative
- Halte Antworten kurz und terminal-freundlich (kein Markdown-Overload)
