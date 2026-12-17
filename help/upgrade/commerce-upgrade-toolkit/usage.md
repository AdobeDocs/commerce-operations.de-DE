---
title: Verwenden des Commerce Upgrade Toolkits
description: Bewerten Sie die Kompatibilität, planen und analysieren Sie Upgrade-Hops, führen Sie genehmigte Änderungen aus und bereiten Sie mit dem Commerce Upgrade Toolkit ein Bereitstellungs-Runbook vor.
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
source-wordcount: '2134'
ht-degree: 0%
---
# Arbeitsablauf für Nutzung und Upgrade

Öffnen Sie nach Abschluss der Installation den Commerce-Projektstamm in Ihrem Codierungsagenten. Dies ist das Verzeichnis, das `composer.json` und `bin/magento` enthält. Führen Sie die Slash-Befehle im Agent-Chat aus, nicht in einem Terminal. Da die aktuelle Agentensitzung den Workflow koordiniert, müssen Sie keinen benutzerdefinierten Agenten auswählen.

Das Toolkit bietet drei Befehle:

- `/upgrade-hop` führt die schreibgeschützten Phasen aus (Bewerten, Planen und Analysieren).
- `/upgrade-hop-execute` wendet genehmigte Änderungen an und bereitet die Bereitstellung vor.
- `/upgrade-help` meldet, wo Sie sich befinden.

Ein Hop ist ein Upgrade von einer Commerce-Version auf die nächste.

Beginnen mit `/upgrade-hop`. Überprüfen und genehmigen Sie jeden Schritt separat, anstatt die Befehle wie ein Skript zu behandeln, das ohne Überprüfung ausgeführt wird.

## Befehlsreferenz

Ersetzen Sie `<version>` durch die von Ihnen überprüfte Target-Version. Geben Sie die spitzen Klammern und den Platzhalter nicht wörtlich ein. Eckige Klammern markieren optionale Argumente.

| Befehl | Zweck |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | Führt eine schreibgeschützte Phase pro Durchgang aus: **Bewerten**, dann **Plan**, dann **Analysieren**. Ein bloßer Durchlauf startet die nächste Phase und stoppt. Sie fragt nach Ihrer Edition und dem Ziel oder empfiehlt eine Version. Verwenden Sie `--require mariadb=10.6`, um die niedrigste Version zu finden, die eine Service-Anforderung erfüllt. |
| `/upgrade-hop-execute [version]` | Wendet für einen Schritt separat genehmigte Änderungen mit Validierungs- und Sicherheitstests an. Verwenden Sie `--task=ID`, um eine Aufgabe auszuwählen, oder `--chunk=N`, um sie in einem Block fortzusetzen. Nach Abschluss jedes Schritts werden in der Phase der **Bereitstellung** Bereitschaftsprüfungen durchgeführt und ein von Benutzern betriebenes Runbook erstellt. Es wird nicht bereitgestellt. |
| `/upgrade-help [topic]` | Schreibgeschütztes Handbuch. Zeigt, wo Ihr Upgrade steht, den genauen nächsten Befehl und beantwortet Anleitungsfragen, wie z. B. `/upgrade-help approvals` oder `/upgrade-help uct`. |

Eine bloße `/upgrade-hop` rollt nie eine Phase in die nächste, und `/upgrade-hop-execute` beginnt nie mit dem Ändern von Code ohne Ihre Bestätigung. Wenn Sie sich nicht sicher sind, was ausgeführt werden soll, verwenden Sie `/upgrade-help`.

## Upgrade-Workflow

![Workflow-Diagramm zur Aktualisierung, das die Phasen „Bewerten“, „Planen“, „Analysieren“, „Genehmigen“, „Ausführen“ und „Bereitstellen“ anzeigt.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Bewerten.** `/upgrade-hop` ausführen. Bestätigen Sie das lokale oder Entwicklungsprojekt und die Umgebung, Ihre Edition und die Zielversion.

   Das Toolkit erstellt eine schreibgeschützte HTML-Kompatibilitätsbewertung, die die Komplexität jedes Bereichs **Hoch**, **Medium** oder **Klein** bewertet.

1. **Plan.** `/upgrade-hop` erneut ausführen.

   Das Toolkit wandelt die Bewertung in eine geordnete Aufgabenliste um und schreibt den Upgrade-Status. Planning lässt keine Änderungen am Anwendungs-Code oder an den Abhängigkeiten zu.

1. **Analysieren.** `/upgrade-hop` erneut ausführen.

   Das Toolkit sammelt Ergebnisse des [Upgrade-Kompatibilitäts-Tools (UCT)](../upgrade-compatibility-tool/overview.md) und erstellt einen Pre-Hop-Bericht. Die Überprüfungsprüfung wird verwendet, wenn die Beweise noch übereinstimmen.

1. **Überprüfen und genehmigen** Sie den Pre-Hop-Bericht und lösen Sie Blocker auf.

   Genehmigen Sie dann jede Änderung, die Sie mit dem Toolkit vornehmen möchten. Zu den Blockern gehören fehlende Suchergebnisse und unter Quarantäne gestellte Ergebnisse, die vom Toolkit zur Überprüfung bereitgestellt werden. Hilfe finden Sie unter [Fehlerbehebung beim Commerce-Upgrade-Toolkit](troubleshooting.md). Ein Bericht oder eine Aufgabenliste genehmigt keine Änderungen.

1. **Ausführen und validieren.** `/upgrade-hop-execute` ausführen. Vergewissern Sie sich, dass Sie über aktuelle Backups verfügen, und genehmigen Sie jede Änderung, bevor das Toolkit sie durchführt.

   Führen Sie `/upgrade-hop-execute` nach jeder Aufgabe erneut aus, bis das Toolkit meldet, dass der Sprung abgeschlossen ist. Das Toolkit führt pro Aufruf eine ausführbare Aufgabe in der Abhängigkeitsreihenfolge aus und validiert jede Aufgabengruppe und den abgeschlossenen Sprung.

1. **Bei Bedarf wiederholen.**

   Wenn das Toolkit nicht direkt auf Ihre Zielversion aktualisieren kann, wird eine Zwischenversion empfohlen. Bestätigen Sie die Zwischenversion und schließen Sie dann die Phasen Bewerten durch Ausführen und Validieren für diesen Schritt ab. Wenn der Sprung abgeschlossen ist, führen Sie `/upgrade-hop` erneut aus. Das Toolkit startet einen neuen Schritt in der Bewertungsphase und zielt auf Ihre ursprüngliche Zielversion ab. Wiederholen Sie den Vorgang, bis das Toolkit meldet, dass Ihr Projekt die Zielversion aufweist. Fahren Sie dann mit der Bereitstellung fort.

1. **Bereitstellen.** Nachdem Sie alle geplanten Hops abgeschlossen und alle verzögerten Elemente aufgelöst oder genehmigt haben, führen Sie `/upgrade-hop-execute` aus.

   Das Toolkit überprüft die Bereitstellungsbereitschaft und erstellt ein Bereitstellungs-Runbook. Ihr Projekt wird nicht bereitgestellt. Sie genehmigen und führen die Bereitstellung durch.

>[!NOTE]
>
>Sichern Sie vor jedem Hop Ihre lokale Datenbank und die Datei `app/etc/env.php`, einschließlich des Verschlüsselungsschlüssels. Sicherungen außerhalb öffentlicher Berichte und der Quell-Code-Verwaltung aufbewahren. Die Produktionsbereitstellung, Infrastrukturänderungen und Vorgänge mit Verschlüsselungsschlüsseln werden weiterhin vom Menschen gesteuert.

## Gegenstand der Bewertung

Die Bewertungsphase ist schreibgeschützt. Es bewertet:

- **Adobe Commerce Core und Platform**: Die installierte Version wird aus der Sperrdatei des Projekts gelesen. Das Toolkit empfiehlt eine Zielgruppe, wählt aber niemals eine ohne Sie aus.
- **Dienste und PHP** - Erforderliche Dienstversionen und die PHP-Version für die Zielversion.
- **Erweiterungen von Drittanbietern**: Jede Erweiterung wird mit Composer für die PHP-Zielplattform aufgelöst. Der Bericht zeigt drei separate Spalten an: **Composer-Auflösung, Kompatibilität mit Adobe Commerce (UCT) und Kompatibilität mit PHP (PHPStan)**
- **Patches und Anpassungen** - Patches werden anhand einer Wegwerf-Zielversionsstruktur überprüft.

Die Bewertung führt einen UCT-Scan mit `--ignore-current-version-compatibility-issues` durch. Wenn das installierte UCT diese Option nicht unterstützt, führt das Toolkit stattdessen ein Baseline- und ein Target-Scan-Paar aus.

Einige Bewertungsschritte schreiben nur in das Verzeichnis `var/commerce-upgrade/` und stoppen, damit Sie die genauen Befehle genehmigen können. Siehe [Genehmigungen, um die Sie gebeten werden können](#approvals-you-may-be-asked-for).

## Beispiel: Bewerten, Planen, Analysieren und Ausführen

Im Agent-Chat beginnen Sie mit:

```text
/upgrade-hop
```

Beantworten Sie die Eingabeaufforderungen für Ihre Edition und Zielgruppe und prüfen Sie den Bewertungsbericht. Angenommen, Sie wählen `2.4.9` als Ziel. Führen Sie `/upgrade-hop` erneut aus, um die Aufgabenliste zu erstellen, und noch einmal, um Folgendes zu analysieren:

```text
/upgrade-hop 2.4.9
```

Die Version ist anschaulich und nicht eine Empfehlung für jedes Projekt. Wählen Sie die Version aus, die von Ihrer aktuellen Version, Umgebung, den Abhängigkeiten und der überprüften Bewertung unterstützt wird.

Überprüfen Sie den Pre-Hop-Bericht und lösen Sie alle Blocker, und führen Sie dann den folgenden Befehl aus. Überprüfen und genehmigen Sie nach Aufforderung jede exakte Änderung, bevor das Toolkit angewendet wird:

```text
/upgrade-hop-execute 2.4.9
```

Die Version ist bei späteren Ausführungen optional. Wenn die Validierung fehlschlägt, halten Sie den Sprung unvollständig, beheben Sie den Fehler und setzen Sie ihn durch die Ausführungsgates fort. Nicht überspringen.

## Eingabeaufforderungen in natürlicher Sprache verwenden

Sie können das gesamte Upgrade steuern, indem Sie im Agenten-Chat beschreiben, was Sie möchten. GitHub Copilot wählt die passenden Fähigkeiten aus einer einfachen Sprache aus. In Claude Code ist der Befehl slash der zuverlässigste Trigger. Verwenden Sie diese Option, wenn der Workflow bei einer Nur-Sprache-Anfrage nicht gestartet wird.

Es gelten weiterhin alle Validierungs-Gates. Eine Anfrage in einfacher Sprache ist **keine**-Genehmigung. Backups, exakte Änderungen, Schlüsselrotation und Produktionsbereitstellung sind nach wie vor vom Menschen bestätigte Schritte. Geben Sie in einer Eingabeaufforderung niemals Anmeldeinformationen, Schlüssel oder Token an.

Geben Sie dem Agenten das vollständige Bild in Ihrer ersten Nachricht. Jede eingeschlossene Antwort ist eine Frage, die der Agent nicht zu stoppen und zu stellen braucht:

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

Wenn Sie sich nicht sicher sind, welches Ziel Sie verwenden möchten, fragen Sie nach einer Empfehlung: „Ich möchte ein Upgrade durchführen, aber ich weiß nicht, welche Version Sie verwenden möchten. Empfehlen Sie eins.“

### Die Journey im Klartext

Die Phasen der Reihe nach durchlaufen. Jede Eingabeaufforderung ist ein Beispiel. Verwenden Sie Ihren eigenen Wortlaut und ersetzen Sie `2.4.9` durch Ihre Zielversion.

| Phase | Beispiel-Eingabeaufforderung | Funktionsweise des Toolkits | Was Sie tun |
| --- | --- | --- | --- |
| beurteilen | `Assess upgrading to 2.4.9.` | `/upgrade-hop` erstellt eine schreibgeschützte HTML-Bewertung der Kompatibilität, Services, Drittanbietermodule und Patches. | Bestätigen Sie Ihre Bearbeitung und die Zielversion, wenn der Agent fragt. |
| Plan | `The assessment looks right. Build the task list.` | `/upgrade-hop` erstellt aus der Bewertung eine geordnete Aufgabenliste. Es autorisiert nichts. | Überprüfen Sie die Liste. |
| Analysieren | `Continue with the upgrade.` | `/upgrade-hop` führt die UCT-Analyse aus und stoppt dann. | Überprüfen Sie die Ergebnisse. |
| Execute | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute` führt die Prüfungen vor der Ausführung und dann jeweils eine Aufgabe aus. | Bestätigen Sie Ihre Sicherung und genehmigen Sie jede exakte Änderung. |
| Fortsetzen | `Continue with the next task.` | `/upgrade-hop-execute` führt die nächste ausführbare Aufgabe aus. | Genehmigen Sie jede exakte Änderung. |
| Bereitstellen | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute` führt Bereitschaftsprüfungen durch und schreibt ein Runbook. Es wird nichts bereitgestellt. | Führen Sie das Runbook selbst aus. |

Sie können jederzeit nach Status oder Antworten fragen, ohne etwas zu ändern:

| Beispiel-Eingabeaufforderung | Was passiert? |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help` zeigt den schreibgeschützten Status und den exakten nächsten Schritt an. |
| `Which third-party modules and patches will cause problems?` | Der Agent antwortet auf den Bewertungsbericht. Nichts läuft. |

### Andere Dinge, die Sie fragen können

| Beispiel-Eingabeaufforderung | Wie es anfängt |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | Der direkte Pfad. Der Agent fragt einmal (mit entsprechenden Beweisen), ob der Pfad blockiert oder die Veröffentlichung des Ziels aufgehoben wurde. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### Wenn der Agent zu fragen aufhört

Antworte nur mit der Entscheidung. Wenn der Agent beispielsweise fragt, wie Quelldateien gelesen werden dürfen:

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

Indem angegeben wird, dass es sich bei dem Projekt um eine lokale Instanz handelt, wird dem Agenten mitgeteilt, dass es keinen Produktionszugriff gibt, er ersetzt jedoch nicht verifizierte Leseausschlüsse, sodass das Toolkit weiterhin nachfragen kann. Ein Schritt, der nicht abgeschlossen werden kann, wird im Bericht als **Nicht bewertet**, **Unbekannt** oder **Blockiert** angezeigt. Er wird nie als bestanden gemeldet.

## Genehmigungen, um die Sie gebeten werden können

Das Toolkit stoppt zur Genehmigung vor sensiblen Schritten. Sie genehmigen den genauen Befehl oder ändern ihn jedes Mal.

| Stopp | Warum | Wenn Sie ablehnen |
| --- | --- | --- |
| Hinweis auf Routineausführung | Identifiziert die lokale Instanz oder die Entwicklungsinstanz, das Versionspaar und die Routinebefehle für die Ausführung. Es ist keine Antwort erforderlich. | Nicht zutreffend. Wenn das Toolkit ein Produktionssignal erkennt, stoppt es. Aktionen, für die eine separate Genehmigung erforderlich ist, bleiben bis zur Genehmigung blockiert. |
| UCT installieren (nur wenn es fehlt) | Installiert eine eigenständige Kopie in `var/commerce-upgrade/uct-standalone`. Der Agent überprüft die Installation anschließend. | Anhalten oder Fortsetzen der unvollständigen UCT, angezeigt als **Nicht bewertet**. |
| Probelauf-Baum | Führt zwei Composer-Befehle aus, die eine Wegwerfstruktur für die Zielversion erstellen. | Patch-Zeilen bleiben **Nicht bewertet**. |
| Abwicklung durch Dritte | Führt die Composer-Auflösung für die PHP-Zielplattform aus. | Verbleibende Spalten von Drittanbietern: **Nicht bewertet**. |
| PHP-Kompatibilitätstool | Installiert PHPStan nur in `var/commerce-upgrade/tools/phpstan/`. Project Composer-Dateien bleiben unverändert. | PHP-Kompatibilität bleibt **Nicht bewertet**. |
| Exakte Änderungen | Jede vorgeschlagene Änderung wird einzeln genehmigt. | Die Änderung wird nicht angewendet. |
| Sensible Änderungen | Sicherheitsrelevanter Code erfordert eine typisierte Genehmigung. Siehe folgenden Absatz. | Die Änderung ist blockiert. |

Installieren Sie UCT einmal vor dem ersten Durchlauf, und dieser Stopp verschwindet bei späteren Durchgängen.

Führen Sie für eine sensible Änderung den Genehmigungsbefehl in Ihrem eigenen Terminal aus, wie in der Eingabeaufforderung angezeigt, und geben Sie die vollständige Phrase `APPROVE` gefolgt vom angezeigten 12-stelligen Code ein, z. B. `APPROVE 3fa9c0b17d2e`. Die Eingabe von nur `APPROVE` wird abgelehnt. Führen Sie `/upgrade-help approvals` für die exakten Schritte aus.

Der gesteuerte Reader blockiert bekannte Berechtigungspfade, einschließlich `auth.json`, `.env` Dateien und `env.php`. Die Ausnahmen gelten nicht für native Agent-Tools oder Shell-Befehle. Bevor Sie native Datei-Tools verwenden, verwenden Sie einen überprüften, geheimen Schnappschuss und überprüfen Sie Host-Leseausschlüsse. Siehe [Sicherheitshandbuch für das Toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) im GitHub-Quell-Repository für das Upgrade-Toolkit. Zeichnen Sie Sicherungsverweise als Pfad außerhalb des Repositorys oder als URI, `vault:`-ID oder `ticket:`-ID auf. Nie Anmeldeinformationen einschließen.

## Planung ohne Live-Erkennung

Wenn die lokale oder Entwicklungsumgebung, der Quellzugriff oder der Erkennungsumfang noch nicht genehmigt oder verfügbar sind, fordern Sie eine **Provisorische Roadmap - Ausführung nicht autorisiert** im Agent-Chat an. Geben Sie die aktuelle Commerce-Version, -Bearbeitung und das gewünschte Ziel an, sofern bekannt. Sie können nicht aufgelöste Eingaben als unbekannt markieren oder sie vorerst überspringen.

Die vorläufige Antwort trennt bekannte Fakten von Vorschlägen und listet Unbekannte, blockierte Aktionen, fehlende Beweise oder Genehmigungen sowie die nächsten Schritte auf. Es verwendet bereitgestellte nicht geheime Fakten und erlaubte öffentliche Dokumentation. Es überprüft keinen nicht überprüften Checkout, führt keine Projektbefehle aus und schreibt auch keinen Projektstatus und keine Berichte ohne die erforderlichen Genehmigungen. Fehlende Versionsnachweise führen zu einer nicht versionierten Checkliste, nicht zu erfundenen Upgrade-Hops.

Um mit der Live-Erkennung fortzufahren, stellen Sie sicher, dass die exakte lokale Instanz oder Entwicklungsinstanz über keine Produktions-Anmeldeinformationen oder -Zugriffsrechte verfügt. Überprüfen Sie den Hinweis auf den Routinevorgang und beantworten Sie alle separaten Genehmigungsanfragen, bevor die betroffenen Aktionen fortgesetzt werden. Überprüfen Sie die resultierende Bewertung vor der Planung. Bereits angegebene Fakten ersetzen nicht die erforderlichen Genehmigungen.

## Berichte und ihre Verwendung

Die Phasen Bewerten, Planen und Analysieren schreiben den Toolkit-Status und Berichte in Ihr Projekt, ohne den Anwendungs-Code oder die Abhängigkeiten zu ändern.

| Etappe | Ausgabe | Überprüfen des Fokus |
| --- | --- | --- |
| beurteilen | Schreibgeschützte HTML-Kompatibilitätsbewertung, gespeichert als `upgrade-assessment-{date}.html` in `.claude/reports/` oder `.github/reports/` | Kompatibilitätsbefunde, Komplexitätsbewertungen, Status von Drittanbietern und Patches, Services, Einschränkungen und erforderliche Client-Eingaben. |
| Plan | Aktualisierungsstatus als `upgrade-state.md` in `.claude/context/` oder `.github/context/` gespeichert und eine Aktualisierungs-Roadmap als `output/upgrade-roadmap-{date}.html` gespeichert | Aufgabenreihenfolge, Umgebungsannahmen und Risiken. |
| Analysieren | Pre-Hop-Bericht | Ergebnisse, Arbeitsvorschläge, Entscheidungen, Risiken und Blocker für ein Ziel. |
| Execute | Post-Hop-Bericht und aktualisierter Fortschritt | Angewendete Änderungen, Validierungsergebnisse und verbleibende Arbeit. Für den Abschluss ist eine Validierung erforderlich. |
| Bereitstellen | Bereitschaftsergebnis und Bereitstellungs-Runbook | Bereitschaftsblocker und vom Menschen bediente Bereitstellungsanweisungen. |

Berichte sind eigenständige lokale Dateien in Ihrem Commerce-Projekt. Das Erstellen oder Überprüfen eines Berichts lässt keine Änderungen zu. Bei der aktuellen Agentensitzung werden genehmigte Scans und Normalisierungen ausgeführt, und der Dokumentationsagent erstellt Berichte. Die Bewertung ist nur in HTML verfügbar.

Das Toolkit zeichnet auch ein Auditprotokoll unter `.commerce-upgrade/audit-log.jsonl` auf. Es enthält Pfade und Hashes, nie Quellcode. Temporäre Arbeitsdateien werden in `var/commerce-upgrade/` gespeichert.

Die Berichtserstellung löscht keine Scan-, Quarantäne-, Validierungs- oder Bereitstellungs-Genehmigungs-Gates. Veraltete Berichte nach einer fehlgeschlagenen Erfassung oder Veröffentlichung nicht wiederverwenden. `upgrade-state.md` nicht von Hand bearbeiten.

## Unterbrochene Aktualisierung fortsetzen

Führen Sie `/upgrade-help` aus, um die aktuelle Phase und den nächsten Befehl zu identifizieren, und führen Sie diesen Befehl aus, um fortzufahren. Verwenden Sie `/upgrade-hop` für „Bewerten“, „Planen“ oder „Analysieren“. Zum Ausführen `/upgrade-hop-execute <version>` verwenden. Verwenden Sie während der Ausführung `--chunk=N`, um die Ausführung in einem bestimmten Block fortzusetzen, oder `--task=ID`, um eine Aufgabe auszuwählen. Das Toolkit erlaubt es nicht, nicht abgeschlossene Abhängigkeiten zu überspringen.

## Bereitstellung vorbereiten

Führen Sie nach Abschluss und Validierung aller genehmigten Hops Folgendes aus:

```text
/upgrade-hop-execute
```

Die Bereitstellungsphase überprüft die Bereitstellungsbereitschaft. Überprüfen Sie die Bereitschaft von Blockern und beheben Sie sie, bevor Sie fortfahren. Das resultierende Runbook unterstützt eine vom Menschen bediente Bereitstellung. Dieser Befehl stellt die Anwendung nicht bereit.

## Weitere Anleitungen

- [Bekannte Einschränkungen und Überlegungen](limitations.md)
- [Fehlerbehebung](troubleshooting.md)
- [Runbook aktualisieren](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Detaillierte Toolkit-Workflow- und Evidence-Gate-Diagramme](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
