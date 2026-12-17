---
title: Installieren und Einrichten des Commerce Upgrade-Toolkits
description: Erfahren Sie, wie Sie das Commerce Upgrade Toolkit installieren und Ihr Adobe Commerce-Projekt für KI-unterstützte Upgrades mit GitHub Copilot oder Claude Code konfigurieren.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# Installation und Einrichtung

Richten Sie das Commerce Upgrade Toolkit ein, um Adobe Commerce-Upgrades mit GitHub Copilot oder Claude Code zu bewerten, zu planen und durchzuführen. Wählen Sie Ihr Host-Terminal oder einen vorhandenen Linux-Entwicklungs-Container aus, um das Toolkit-Plug-in zu installieren und das Commerce-Projekt zu konfigurieren, das Ihr Codierungs-Agent verwendet.

>[!NOTE]
>
>Das Commerce Upgrade Toolkit befindet sich derzeit in der Beta-Phase. Funktionen, Befehle und Verhalten können sich vor der allgemeinen Verfügbarkeit ändern.

Das Commerce Upgrade Toolkit verwendet das [Upgrade-Kompatibilitäts-Tool](../upgrade-compatibility-tool/overview.md) (UCT), um Ihr Projekt zu bewerten, und führt Sie dann durch die Planung und Anwendung des Upgrades.

## Voraussetzungen

Für die Installation gelten folgende Anforderungen. Weitere Anforderungen für Ihre erste Bewertung finden Sie unter [Projekt in Ihrem Codierungsagenten öffnen](#open-the-project-in-your-coding-agent).

| Anforderung | Details |
| --- | --- |
| Entwicklungsumgebung | Node.js 22 oder höher und npm, installiert auf Ihrem Host (macOS, Linux oder Windows über WSL) oder im Linux-Entwicklungs-Container des Projekts. Das native Windows-Setup wird nicht unterstützt. |
| Commerce-Projekt | Ein vorhandener lokaler Checkout oder Entwicklungs-Checkout mit `composer.json` und `bin/magento`, der vom normalen Entwicklungsbenutzer geschrieben werden kann. Bei der Einrichtung des Hosts dürfen der Projektpfad und seine übergeordneten Verzeichnisse keine symbolischen Links enthalten. |
| Codierungsmittel | GitHub Copilot oder Claude Code, installiert und authentifiziert. |

>[!NOTE]
>
>Verwenden einer Entwicklungsumgebung ohne Produktionszugriff oder Anmeldeinformationen. Führen Sie Setup nicht als Root aus und verwenden Sie `sudo` nicht zur Installation des Toolkits. Sichern Sie vor dem Upgrade Ihre lokale Datenbank und die Datei `app/etc/env.php`.

## Funktionsweise des Setups

Der Befehl `aio commerce upgrade tools-setup` lädt das Toolkit von npm herunter und installiert Workflow-Dateien für den ausgewählten Codierungsagenten in Ihrem Commerce-Projekt. Die installierte Version und die Integrität der verwalteten Datei werden überprüft und `upgrade-workflow.md` und `upgrade-runbook.md` werden dann in den Ordner `docs/` des Projekts kopiert. Setup schreibt Toolkit-Dateien, installiert jedoch weder UCT noch ändert es Anwendungs-Code, npm-Abhängigkeiten des Projekts oder die npm-Sperrdatei des Projekts.

Wenn Sie aufgefordert werden, ein Agenten-Toolkit für Ihr Projekt auszuwählen, wählen Sie GitHub Copilot oder Claude Code. Das Plug-in `@adobe/commerce-upgrade-toolkit` stellt den Einrichtungsbefehl bereit und ist das einzige erforderliche Plug-in. `aio commerce extensibility tools-setup` nicht ersetzen, da dadurch andere Tools für die Commerce-Erweiterbarkeit konfiguriert werden.

| Agent | Installierte Dateien | Versionsmarkierung |
| --- | --- | --- |
| GitHub-Copilot | `.github/` Anweisungen, Agenten, Fähigkeiten und Helfer | `.github/context/.commerce-upgrade-version` |
| Claude Code | `.claude/` Workflows und Helper plus `CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

Nur nach Abschluss der Einrichtung der Berichte fortfahren. Ein heruntergeladenes Paket oder eine Versionsmarkierung allein beweist nicht, dass das Setup erfolgreich war. Beheben Sie gemeldete Fehler, bevor Sie einen Workflow starten.

## Auswählen, wo das Setup ausgeführt werden soll

Wählen Sie unten eine Setup-Umgebung aus. Installieren Sie in beiden Umgebungen Adobe I/O CLI und das Toolkit-Plug-in, führen Sie dann das Setup aus und wählen Sie [!UICONTROL GitHub Copilot] oder [!UICONTROL Claude Code] aus. Beide Optionen kopieren Workflow-Dateien in dasselbe Commerce-Projekt. Sie müssen das Toolkit nicht an beiden Stellen installieren.

Für Option A werden Node.js, Adobe I/O-CLI und das Toolkit-Plug-in auf Ihrem Host ausgeführt. Sie müssen sie nicht in Ihrem Commerce-Container installieren.

- **Option A: Host-Terminal** — Verwenden Sie macOS, Linux oder Windows über WSL. Wählen Sie diese Option aus, wenn Sie mit macOS arbeiten oder der Entwicklungs-Container die npm-Registrierung nicht erreichen kann.
- **Option B: Linux-Entwicklungs-Container** — Verwenden Sie diese Option, wenn Sie die CLI und das Plug-in lieber im Container installieren möchten. Der Container muss Node.js 22 oder höher und Zugriff auf die npm-Registrierung haben.

| Komponente | Wo er läuft |
| --- | --- |
| Adobe I/O-CLI, Toolkit-Plug-in und Setup | Auf dem Host für Option A oder im Entwicklungs-Container für Option B. |
| Codierungsmittel | Auf dem Host mit Zugriff auf denselben Commerce-Checkout und dieselben installierten Workflow-Dateien. |
| Magento-, Composer- und UCT-Befehle | in der vorhandenen Entwicklungsumgebung des Projekts über den von den Workflows erkannten Befehls-Wrapper oder direkt in einer einfachen Linux-Shell. |

Fahren Sie nach Abschluss der gewählten Option mit dem [Öffnen des Projekts in Ihrem Codierungsagenten fort](#open-the-project-in-your-coding-agent).

## Option A: Einrichtung vom Host-Terminal aus

Führen Sie die folgenden Schritte in Ihrem Host-Terminal aus. Verwenden Sie unter Windows SSL anstelle einer nativen Windows-Shell. Ihr Commerce-Container bleibt unverändert.

1. Überprüfen Sie Node.js und npm:

   ```bash
   node --version
   npm --version
   ```

   Überprüfen Sie, ob Node.js Version 22 oder höher ist, bevor Sie fortfahren. Wenn Node.js fehlt oder älter als Version 22 ist, installieren oder aktualisieren Sie es.

1. Installieren Sie Adobe I/O CLI und überprüfen Sie diese:

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   Wenn `aio` bereits installiert ist, überspringen Sie die Installation und führen Sie `aio --version` aus. Wenn npm `EACCES` meldet, verwenden Sie die [Schritte zur Installation auf der Benutzerstartseite](#install-adobe-io-cli) anstelle von `sudo`. Diese Schritte funktionieren auch auf dem Host.

1. Installieren Sie das Toolkit-Plug-in und überprüfen Sie, ob das Setup verfügbar ist:

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   Wenn das Plug-in bereits installiert ist, aktualisieren Sie es mit `aio plugins:update` und überprüfen Sie dann die Setup-Hilfe. Plug-in-Versionen vor 1.0.9 lehnen macOS-Hosts ab.

1. Wechseln Sie zum Commerce-Projekt-Stammverzeichnis auf dem Host und führen Sie das Setup aus:

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   Verwenden Sie den Host-Pfad des Projekts ohne symbolische Links darin oder in den übergeordneten Verzeichnissen. Verwenden Sie `cd -P /path/to/commerce/project`, um einen verknüpften Pfad aufzulösen, bevor Sie Setup ausführen. Wählen Sie **[!UICONTROL GitHub Copilot]** oder **[!UICONTROL Claude Code]** aus, wenn Sie dazu aufgefordert werden. Siehe [Beispiel-Setup-Ausgabe](#example-setup-output).

Wenn das Dateisystem des Projekts die für das Setup erforderlichen geschützten Schreibvorgänge nicht bereitstellen kann, verwenden Sie ein lokales Volume oder das [temporäre Linux-Container-Fallback des Toolkits](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). Auf macOS unterstützen einige Netzwerk- oder externe Volumes nicht die erforderlichen inode-basierten `/.vol` Pfade.

Vergewissern Sie sich, dass Setup den Abschluss meldet, und fahren Sie dann fort, [das Projekt in Ihrem Codierungsagenten zu öffnen](#open-the-project-in-your-coding-agent). Option B muss nicht ausgefüllt werden.

## Option B: Wird im Linux-Entwicklungs-Container eingerichtet

Führen Sie die folgenden Schritte in der Linux-Entwicklungs-Shell des Projekts aus. Die Installation oder Aktualisierung von Tools auf dem Host ändert die Laufzeit des Containers nicht.

### Rufen Sie die Linux-Entwicklungs-Shell auf

Starten Sie die vorhandene Entwicklungsumgebung Ihres Projekts. Geben Sie am **Host-Terminal** seine Linux-Shell mit dem für diese Umgebung dokumentierten Befehl ein.

| Umgebung | Beispiel für Shell-Befehl |
| --- | --- |
| Wärter | `warden shell` |
| Cloud Docker für Commerce | `./bin/magento-docker bash`, wenn vom Projekt bereitgestellt; andernfalls `docker compose run --rm deploy bash`. |
| Markshust Docker Magento | `bin/bash` |
| Andere Docker Compose-Umgebungen | Identifizieren Sie den Entwicklungs-Service mit `docker compose ps` und führen Sie dann `docker compose exec <service> bash` aus. |
| Andere Docker-Umgebungen | Identifizieren Sie den Entwicklungs-Container mit `docker ps` und führen Sie dann `docker exec -it <container> bash` aus. |
| Linux ohne Docker | Verwenden Sie das normale Terminal im Stammverzeichnis des Commerce-Projekts. |

Ersetzen Sie Platzhalter durch den tatsächlichen Service- oder Container-Namen. Wählen Sie einen Dienst, der Commerce bereitstellt, keinen Datenbank- oder Cache-Dienst. Verwenden Sie `sh`, wenn Bash nicht verfügbar ist, und befolgen Sie die Dokumentation Ihrer Umgebung, wenn sich die Shell-Helfer unterscheiden.

Überprüfen Sie in der Entwicklungs-Shell das Betriebssystem und die Laufzeit:

```bash
uname -s
node --version
npm --version
```

Nur fortfahren, wenn `uname -s` Berichte `Linux` erstellt und Node.js Version 22 oder höher ist. Die Installation oder Aktualisierung von Node.js auf dem Host ändert die Container-Laufzeit nicht.

>[!NOTE]
>
>`docker compose run --rm deploy bash` startet einen temporären Container. Lassen Sie die Shell während des Setups offen. Behalten Sie die Startseite des Entwicklungs-Benutzers mit der unterstützten Konfiguration Ihrer Umgebung bei oder erwarten Sie, dass die CLI und das Plug-in nach der Container-Neuerstellung neu installiert werden.

### Installieren von Adobe I/O CLI

Führen Sie diese Befehle separat in der Linux-Entwicklungs-Shell aus.

1. Fügen Sie das benutzereigene Installationsverzeichnis zu `PATH` hinzu:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Diese Zeile in der Shell-Startdatei des Entwicklungsbenutzers beibehalten, z. B. `~/.bashrc` oder `~/.zshrc`.

1. Installieren von Adobe I/O CLI:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   Wenn die CLI für diesen Entwicklungsbenutzer bereits installiert ist, überspringen Sie die Installation.

1. Überprüfen Sie die CLI:

   ```bash
   aio --version
   ```

### Installieren des Toolkit-Plug-ins

Installieren Sie das Plug-in in derselben Linux-Shell und überprüfen Sie, ob der Installationsbefehl verfügbar ist:

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

Wenn das Plug-in bereits installiert ist, aktualisieren Sie es mit `aio plugins:update` und überprüfen Sie dann die Setup-Hilfe.

### Einrichten des Commerce-Projekts

Führen Sie das Setup aus dem Stammverzeichnis des Commerce-Projekts aus, um die Workflows für den ausgewählten Codierungs-Agenten zu installieren.

1. Gehen Sie zum Commerce-Projekt-Stammverzeichnis **unter Linux**:

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   Verwenden Sie den Projektpfad des Containers, nicht einen Hostpfad wie `/Users/...`. `cd` überspringen, wenn Sie sich bereits im Stammverzeichnis des Projekts befinden.

1. Setup ausführen:

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]** oder **[!UICONTROL Claude Code]** bei Aufforderung. Einen Agenten explizit auswählen:

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   Für Claude-Code verwenden Sie `--agent "Claude Code"`. Siehe [Beispiel-Setup-Ausgabe](#example-setup-output).

Die CLI und das Plug-in werden getrennt von der Commerce-Quelle auf der Startseite des Container-Benutzers installiert. Wenn diese Startseite nicht beibehalten wird, installieren Sie die CLI und das Plug-in neu, nachdem der Container neu erstellt wurde.

Vergewissern Sie sich, dass Setup den Abschluss meldet, und fahren Sie dann fort, [das Projekt in Ihrem Codierungsagenten zu öffnen](#open-the-project-in-your-coding-agent). Option A muss nicht ausgefüllt werden.

## Öffnen Sie das Projekt in Ihrem Codierungsagenten

Öffnen Sie denselben Commerce-Checkout in GitHub Copilot oder Claude Code und starten Sie die Agentensitzung neu oder laden Sie sie neu.

Bevor Sie mit Ihrer ersten Bewertung beginnen, überprüfen Sie diese Anforderungen. Sie müssen das Toolkit nicht installieren.

| Anforderung | Details |
| --- | --- |
| Backups | Eine Sicherung Ihrer lokalen Datenbank und `app/etc/env.php`, einschließlich des Verschlüsselungsschlüssels, wird vor jedem Upgrade-Hop erstellt. Speichern Sie die Backups außerhalb des Projekt-Repositorys. |
| Dokumentationsforschung | Python 3 mit einem vertrauenswürdigen CA-Speicher und cURL, verfügbar, wo der Codierer Recherchen durchführt. |
| Prüfung der Vereinbarkeit | Eine vollständige Bewertung erfordert einen funktionierenden UCT, erfolgreiche erforderliche Scans und unterstützte Normalisierungen. Fehlt die UCT, kann der Agent eine eigenständige Kopie in das Projekt installieren, nachdem Sie die genauen Befehle genehmigt haben. |

Bei beiden Setup-Optionen kann der Agent auf dem Host ausgeführt werden, wenn die installierten Dateien im selben Checkout durch den Bindungs-Mount oder die bidirektionale Synchronisierung des Projekts sichtbar sind. Vor dem Neuladen auf Synchronisierung warten.

Die Workflows erkennen Warden, Cloud Docker, Markshust, andere Docker-Setups oder eine einfache Linux-Shell und führen Magento-, Composer- und UCT-Befehle in dieser Entwicklungsumgebung durch den entsprechenden Wrapper aus, z. B. `warden shell --`. Die Installation von Workflow-Dateien auf dem Host gewährt keine Berechtigung zum Ausführen von Projektvorgängen außerhalb der genehmigten Entwicklungsumgebung.

Führen Sie im **Agent-Chat, nicht im Terminal**, Folgendes aus:

```text
/upgrade-hop
```

Mit dem ersten Durchgang wird die Bewertungsphase gestartet, d. h. eine schreibgeschützte Kompatibilitätsbewertung. Der Agent fragt nach Ihrer Edition und Zielversion oder empfiehlt eine Zielversion. `/upgrade-hop` für jede nächste Phase erneut ausführen. Fahren Sie mit der [Nutzung und dem Upgrade-Workflow](usage.md) für den vollständigen Workflow fort oder führen Sie `/upgrade-help` jederzeit aus, um den nächsten Schritt anzuzeigen.

Sie können Ihre Wünsche auch in verständlicher Sprache beschreiben, z. B.: „Bewertung der Aktualisierung dieses Projekts auf Adobe Commerce 2.4.9“. Siehe [Eingabeaufforderungen in natürlicher Sprache](usage.md#use-natural-language-prompts).

## Eingabeaufforderungen zur Editor-Genehmigung reduzieren (optional)

Der Codierungs-Agent oder der Editor kann separat die Berechtigung zum Ausführen von Terminal-Befehlen anfordern. Um diese Eingabeaufforderungen zu reduzieren, konfigurieren Sie mithilfe Ihrer Agenten- oder Editor-Berechtigungseinstellungen Genehmigungen für exakte, schreibgeschützte Befehle.

Die folgenden Beispiele verwenden die Claude-Code-Installation:

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

Verwenden Sie für den GitHub-Copilot `.github/` anstelle von `.claude/` im Helper-Pfad.

`bin/magento --version` unterliegt der Genehmigung vor Ausführung, da PHP vom Checkout und seinen Abhängigkeiten aus ausgeführt wird.

Wenn ein Befehl über einen Umgebungs-Wrapper ausgeführt wird, schließen Sie den Wrapper in das konfigurierte Muster ein. Ersetzen Sie beispielsweise `"/^php -v$/"` durch `"/^warden shell -c 'php -v'$/"`, um `warden shell -c 'php -v'` zu entsprechen. Lassen Sie Befehle, die direkt auf dem Host ausgeführt werden, unumschlossen.

>[!NOTE]
>
>Befehle nicht allgemein genehmigen oder eine Option „Alle zulassen“ aktivieren. Halten Sie die Genehmigung auf exakte, schreibgeschützte Befehle beschränkt. Diese Berechtigungen ersetzen keine Toolkit-Workflow-Genehmigungen.

## Toolkit aktualisieren

Aktualisieren Sie das CLI-Plug-in an der Stelle, an der Sie es installiert haben (den Host für Option A oder den Container für Option B), und als denselben Benutzer:

```bash
aio plugins:update
```

Plug-in-Versionen vor 1.0.9 lehnen macOS-Hosts ab, aktualisieren Sie das Plug-in also, bevor Sie Setup erneut ausführen.

Führen Sie im Stammverzeichnis des Commerce-Projekts in derselben Umgebung das Setup erneut aus und wählen Sie denselben Agenten aus:

```bash
aio commerce upgrade tools-setup
```

Setup behält die projekteigenen Anweisungen und den Status bei, meldet Änderungen an verwalteten Dateien und lehnt Downgrades ab. Plug-in-Aktualisierungen sind unabhängig von der Aktualisierung von projektinstallierten Workflows. Führen Sie das Projekt-Setup nach der Aktualisierung des Plug-ins erneut aus und starten Sie dann den Codierungsagenten neu oder laden Sie ihn neu.

Beenden Sie vor dem Fortsetzen einer beibehaltenen Installation bestehende Agentensitzungen, und lesen Sie die [Hinweise zur Installation vorhandener Komponenten](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md). Beim Aktualisieren verwalteter Assets werden zuvor erteilte Hostberechtigungen nicht widerrufen oder alle veralteten Hooks entfernt.

Siehe [Fehlerbehebung](troubleshooting.md), wenn die Installation oder Aktualisierung fehlschlägt.

## Setup-Befehlsoptionen {#setup-options}

Verwenden Sie diese Optionen zusammen mit `aio commerce upgrade tools-setup`, um den Codierungsagenten, das Projektverzeichnis oder die Toolkit-Version auszuwählen.

| Option | Zweck |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot` oder `Claude Code`. Eingabeaufforderungen, wenn ausgelassen. |
| `--project`, `-p` | Select ist ein vorhandenes Commerce-Projekt. Standardmäßig wird das aktuelle Verzeichnis verwendet. |
| `--tools-version`, `-v` | Select ist eine exakte Toolkit-Version oder ein npm-Tag. Standardwert ist `latest`. |

## Beispiel-Setup-Ausgabe

Die folgenden Beispiele zeigen die Setup-Ausgabe für GitHub Copilot und Claude Code nach der Installation des Plug-ins. Projektpfade sind Platzhalter; Versionsnummern, Paketanzahl und Timing variieren je nach Installation.

### GitHub-Copilot

Dieses Beispiel zeigt eine abgeschlossene GitHub-Copilot-Installation, einschließlich der kopierten Workflow-Dateien und der nächsten Schritte.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Claude Code

In diesem Beispiel wird ein Projekt verwendet, das bereits `CLAUDE.md` enthält. Setup behält die vorhandene Datei bei.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
