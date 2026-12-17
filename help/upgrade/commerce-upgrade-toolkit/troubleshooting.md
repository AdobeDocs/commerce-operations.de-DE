---
title: Fehlerbehebung beim Commerce Upgrade Toolkit
description: Beheben von Problemen mit der Installation des Commerce Upgrade Toolkits, der Entwicklungsumgebung, der UCT-Erfassung, der Normalisierung und dem unterbrechungsfreien Update.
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# Fehlerbehebung

Beheben Sie gemeldete Fehler, bevor Sie einen Workflow neu starten. Eine fehlgeschlagene Einrichtung, ein fehlgeschlagener Scan oder eine fehlgeschlagene Normalisierung ist keine erfolgreiche Bewertung und darf nicht durch veraltete Berichte ersetzt werden.

## Installations- und Umgebungsprobleme

Auf dem Hostcomputer installierte Tools sind nicht in einem Docker-Container verfügbar, und für einen Benutzer installierte Tools sind für einen anderen Benutzer nicht verfügbar. Führen Sie jede Prüfung in derselben Umgebung und als derselbe Benutzer aus, den Sie für das Setup verwendet haben:

Wenn Sie Setup in einem Container ausgeführt haben, führen Sie die Prüfungen in diesem Container aus.

Wenn Sie das Setup auf Ihrem Host ausgeführt haben, führen Sie die Prüfungen im selben Host-Terminal, in macOS, Linux oder [!DNL Windows Subsystem for Linux] (WSL) aus.

| Symptom | Wiederbelebung |
| --- | --- |
| `aio: command not found` in Docker | Installieren Sie Adobe I/O CLI für den Entwicklungsbenutzer des Containers und fügen Sie `$HOME/.local/bin` zu `PATH` hinzu. Die Host-Installation installiert sie nicht im Container. |
| CLI oder Plug-in wird nach der Neuerstellung des Containers ausgeblendet | Behalten Sie die Startseite des Entwicklungsbenutzers bei oder installieren Sie die Tools mithilfe der unterstützten Konfiguration der Umgebung im Entwicklungs-Image. Installieren Sie andernfalls neu. |
| npm-Berichte `EACCES` | Verwenden Sie das benutzereigene Installationspräfix, das unter [Installation](installation.md) beschrieben wird. Bitten Sie den Umgebungs-Maintainer, falsche Home- oder Cache-Eigentümerschaft zu beheben. Führen Sie setup nicht als root aus. |
| Node.js fehlt oder ist älter als 22 | Aktualisieren Sie Node.js in der Umgebung, in der Sie Setup ausführen, auf Version 22 oder höher. Aktualisieren Sie für das Host-Setup Node.js in Ihrem Host oder Ihrer WSL-Shell und führen Sie dann `node --version` aus. Aktualisieren Sie für das Container-Setup das Entwicklungs-Image, erstellen Sie den Container neu, geben Sie ihn erneut ein und führen Sie dann `node --version` aus. Wenn Sie [!DNL Warden] verwenden, lesen Sie [Node.js aktualisieren in Warden](#update-nodejs-in-warden).<br>Host-Laufzeitänderungen aktualisieren den Container nicht. |
| Setup-Befehl nicht erkannt | `@adobe/commerce-upgrade-toolkit` für denselben Benutzer installieren oder aktualisieren. Führen Sie dann `aio commerce upgrade tools-setup --help` aus, um zu bestätigen, dass der Befehl verfügbar ist. Sie benötigen kein separates [!DNL Commerce] CLI-Plug-in. |
| Setup meldet, dass macOS nicht unterstützt wird | Plug-in-Versionen vor 1.0.9 unterstützen keine macOS-Hosts. Führen Sie `aio plugins:update` aus, um das Plug-in zu aktualisieren, und führen Sie dann den Setup-Befehl erneut aus. |
| `getaddrinfo ENOTFOUND registry.npmjs.org` oder ein anderer Netzwerkfehler | Die Umgebung kann die npm-Registrierung nicht erreichen. Wenn Sie in einem Container einrichten, führen Sie stattdessen das Setup von Ihrem Host-Terminal aus aus. |
| NPM-Download gibt `403` oder `404` zurück | Überprüfen Sie die Verfügbarkeit der Registrierung und des Pakets. Wenn der Zugriff auf Ihr konfiguriertes Paket eine Authentifizierung erfordert, verwenden Sie die entsprechenden npm-Berechtigungen. Zugangsdaten nie übertragen. |
| Setup meldet, dass der Projektpfad nicht für geschützte Dateischreibvorgänge verwendet werden kann | Der Pfad oder ein übergeordnetes Verzeichnis enthält eine symbolische Verknüpfung, oder das Dateisystem unterstützt keine geschützten Schreibvorgänge. Verwenden Sie den echten Pfad (z. B. `cd -P /path/to/project`), verschieben Sie das Projekt auf ein lokales Volume oder verwenden Sie das [temporäre Linux-Container-Fallback](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container) des Toolkits. Das native Windows-Setup wird nicht unterstützt. WSL verwenden. |
| `node`, `php` oder ein Scanner als nicht verfügbar gemeldet wird, z. B. `scanner-unavailable` oder `php-tokenizer-unavailable` | Das Tool befindet sich nicht auf der `PATH` der Shell, auf der die Toolkit-Helfer ausgeführt werden. Die mit Homebrew installierten Tools sind in `/opt/homebrew/bin` (Apple-Chip) oder `/usr/local/bin` für Intel Macs verfügbar. Verzeichnis zu `PATH` hinzufügen und erneut ausführen. Das Toolkit meldet die durchsuchten `PATH`, führt jedoch nie eine Kopie aus, die es an anderer Stelle findet. |
| `composer.json` oder `bin/magento` fehlt | Ändern Sie in den Commerce-Projektstamm. Verwenden Sie für die Einrichtung des Hosts den Pfad des Projekts auf dem Host. Verwenden Sie für die Container-Einrichtung den Pfad, unter dem das Projekt im Entwicklungs-Container gemountet wird. |
| Installierte Workflows sind für den Agenten nicht sichtbar | Stellen Sie sicher, dass die Bind-Mount- oder Zwei-Wege-Synchronisierung denselben Checkout anzeigt. Warten Sie auf die Synchronisierung und starten Sie dann die Agentensitzung neu oder laden Sie sie neu. |

## Aktualisieren von Node.js in Warden

So aktualisieren Sie Node.js in einer [!DNL Warden]-Umgebung:

1. `NODE_VERSION=22` in der Datei des Projekts `.env` festlegen.
1. `warden env up -d` ausführen.
1. Führen Sie `warden shell` aus, um den Container erneut einzugeben.
1. Führen Sie `node --version` aus, um die Version zu bestätigen.

Weitere Informationen finden Sie im [Einrichtungshandbuch für das Toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions). Befolgen Sie für andere Bilder die Anweisungen zur Bildanpassung der Entwicklungsumgebung.

## Upgrade-Kompatibilitätstool und Kompatibilitätsnachweise

Unterscheiden Sie eine fehlende ausführbare Upgrade-Kompatibilitäts-Tool-Datei (UCT) von einer fehlgeschlagenen Suche oder einem nicht unterstützten Berichtsformat. Diese erfordern unterschiedliche Wiederherstellungsaktionen.

| Symptom | Wiederbelebung |
| --- | --- |
| UCT fehlt | Das Commerce Upgrade-Toolkit überprüft zuerst registrierte Magento-, Composer- und eigenständige ausführbare Dateien. Das Toolkit-Setup installiert UCT nicht, aber der Agent kann eine eigenständige Kopie in `var/commerce-upgrade/uct-standalone` installieren, nachdem Sie die genauen Befehle genehmigt haben. Änderungen am Projekt-Composer werden von Menschen ausgeführt. |
| UCT-Erfassung ist leer oder der Erfassungspfad wurde geändert | Das Projektverzeichnis ist möglicherweise nicht zwischen dem Host und dem Container freigegeben. Wiederholen Sie nicht dieselbe Aufzeichnung. Validieren Sie den isolierten Runner. Verwenden Sie `--from-container <php container>` nur, wenn sein Bild kompatibles PHP und Node.js hat und unter den Einschränkungen des Runners startet. Verwenden Sie andernfalls ein dediziertes Runner-Bild. |
| UCT-Runner-Bild nicht gefunden | Der Läufer zieht nie Bilder. Verwenden Sie `--image <local image>`, um ein kompatibles Bild auszuwählen, das bereits verfügbar ist, oder erstellen Sie das dedizierte Runner-Bild, indem Sie der `uct-install`-Qualifikation folgen. |
| UCT-Bericht wird als unbrauchbar, ungültig oder veraltet gemeldet | Führen Sie im Agent-Chat `/upgrade-hop --phase=assess --rescan` für eine Bewertung oder `/upgrade-hop --phase=analyze --rescan` für einen Pre-Hop-Bericht aus. Ein Bericht zählt nur, wenn er gut geformt ist und mit den aktuellen Beweisen übereinstimmt. |
| UCT zeigt **Nicht versucht** | Keine UCT-Sonde ausgeführt. Genehmigen Sie den UCT-Installations- oder Erfassungsschritt oder wählen Sie die Option **Unvollständig fortsetzen**. |
| Die Cloud-Metapaket-Version unterscheidet sich von der installierten Produktversion | Dies ist ein Informationswert (`versionDivergence`), kein Blocker. Das Toolkit liest die installierte Version aus der Sperrdatei. |
| UCT-Sonde oder Scan schlägt fehl | Beheben Sie den gemeldeten PHP-, Umgebungs-, Zugriffs- oder Konfigurationsfehler. Führen Sie genehmigte Befehle erneut aus und überprüfen Sie eine erfolgreiche Erfassung für die beabsichtigte Version. |
| Ein Scan ist erfolgreich, aber die Normalisierung lehnt das Schema oder die Diagnose ab | Bewahren Sie die Erfassung als reine Prüfungsnachweise auf. Vom Menschen geprüfte, gesäuberte Armaturen und Adapterunterstützung sind erforderlich. Die Neuinstallation von UCT ist nicht die Lösung. |
| Ergebnisse werden unter Quarantäne gestellt | Halten Sie sie als Blocker menschlicher Überprüfungen sichtbar. Quarantäne nicht als saubere Suche behandeln oder ihre Anzahl löschen. |
| PHP oder UCT wird als nicht bewertet angezeigt | Überprüfen Sie den angegebenen Grund und die Nachbeobachtung durch den Menschen. Explizit unvollständige Berichte erlauben keine Behebung. |
| Baseline- oder Zieldaten fehlen in der Bewertung | Beheben Sie das Erfassungsproblem und führen Sie `/upgrade-hop --phase=assess --rescan` dann im Agent-Chat aus. Erforderliche Aufnahmen und unterstützte Normalisierungen sind für die Vollständigkeit erforderlich. |
| Zeilen von Drittanbietern oder Patches zeigen **Nicht bewertet** | Überprüfen Sie den Grund und die Folgemaßnahmen für die betroffene Zeile. Führen Sie `/upgrade-hop --phase=assess` im Agent-Chat aus und genehmigen Sie den fehlenden Schritt, oder folgen Sie der angegebenen Aktion „Mensch ausführen“. |

Wählen Sie **Manuelles Setup oder Reparieren**, **Weiter unvollständig** oder **Stopp**, wenn die erforderlichen Nachweise nicht verfügbar sind. Nach einer Reparatur durch einen Benutzer überprüft der Agent die ausführbare Datei erneut. Die Bestätigung, dass ein Tool installiert wurde, ist kein Beweis dafür, dass eine Überprüfung erfolgreich war.

## Sicherheitstor und Genehmigungen

| Symptom | Wiederbelebung |
| --- | --- |
| Die Gate-Berichte `review-missing` | Führen Sie `review_change_plan.py review` zuerst für den exakten Plan aus. Jede Änderung am Plan oder an der Schreibrichtlinie erfordert eine neue Überprüfung. |
| Eine Suche ist als bereits vorhanden markiert (`baseline`) und wird nicht blockiert | Der Fund existierte auf identischen Linien vor dem Wechsel. Korrigieren Sie sie in ihrer eigenen überprüften Änderung. Neuer oder bearbeiteter Code und kritische Ergebnisse werden immer blockiert. |
| PHPCS oder PHPUnit wird als nicht installiert gemeldet | Ein fehlendes Tool wird nie als übergeben gezählt. Genehmigen Sie eine Installation der Entwicklungsabhängigkeit oder erfassen Sie `not-applicable: tool not installed` mit einem Grund. |
| Eine vertrauliche Änderung wird bis zur Genehmigung blockiert | Führen Sie den in der Eingabeaufforderung angezeigten Validierungsbefehl in Ihrem eigenen Terminal aus und geben Sie den vollständigen Satz ein, z. B. `APPROVE 3fa9c0b17d2e`. Die Eingabe von nur `APPROVE` wird abgelehnt. Führen Sie `/upgrade-help approvals` für die Schritte aus. |
| `state-validate` meldet einen Sicherungsverweis innerhalb des Projekts | Notieren Sie sich das Backup als absoluten Pfad außerhalb des Repositorys oder als URI, `vault:`-ID oder `ticket:`-ID. Geben Sie keine Anmeldeinformationen an. |
| Ein Hotfix-Patch in `m2-hotfixes/` muss entfernt werden | Keine Agentenrolle kann dieses Verzeichnis bearbeiten. Führen Sie die aufgelisteten Befehle selbst aus. |
| Sie sind sich nicht sicher, welcher Befehl als Nächstes ausgeführt werden soll | `/upgrade-help` ausführen. Es ist schreibgeschützt und zeigt die aktuelle Phase und den exakten nächsten Befehl an. |

## Fehler bei der Dokumentationsforschung

Wenn ein offizieller Dokumentationsabruf HTTP `404` zurückgibt, zeichnet das Toolkit `http-not-found` auf. Dies unterscheidet sich von `401` oder `403` Zugriffsfehlern. Ein falscher Pfad `404` wird erst als solcher behandelt, nachdem eine verknüpfte Ersetzungsseite überprüft wurde. Eine Dokumentations-Abruflücke blockiert nicht unabhängig genehmigte UCT-Arbeiten.

Wenn ein offizieller Dokumentationsabruf HTTP `403` zurückgibt, überprüft der gesteuerte cURL-Fallback TLS und leitet um. Wenn dies ebenfalls fehlschlägt, verwenden Sie den installierten überprüften Browser oder das Fallback für manuelle Dokumente. Deaktivieren Sie keine TLS-Überprüfung und behandeln Sie einen nicht erfolgreichen Abruf nicht als verifizierte Beweise.

## Bewertung oder Planung wird durch fehlende Eingaben oder Genehmigungen blockiert

Fordern Sie eine [vorläufige Roadmap](usage.md#planning-without-live-discovery) an und geben Sie bekannte, nicht geheime Versions- und Bearbeitungsdetails an. Lassen Sie unsichere Werte unbekannt, anstatt sie zu erraten. Die Antwort identifiziert blockierte Aktionen und deren erforderliche Beweise oder Genehmigungen, ohne Projektbefehle auszuführen oder nicht autorisierte Schreibvorgänge durchzuführen.

Bestätigen Sie vor der Live-Erkennung oder den -Scans die genaue lokale oder Entwicklungsumgebung, überprüfen Sie den Hinweis zur Routineausführung und reagieren Sie auf separate Genehmigungsanfragen. Entfernen Sie keine Sicherheitshinweise und gewähren Sie keinen Zugang zur Schutzhülle, um einen Blocker zu umgehen. Wenn erforderliche UCT-Nachweise nicht verfügbar sind, muss ausdrücklich entschieden werden, ob mit einer unvollständigen Bewertung fortgefahren werden soll. Diese Auswahl erlaubt keine Ausführung.

## Unterbrochene Updates oder Veröffentlichungen

Ein Fehler nach der Veröffentlichung bedeutet nicht, dass keine Dateien geändert wurden. Beenden Sie die betroffenen Agent- und Setup-Sitzungen. Überprüfen Sie den überprüften Arbeitsbereich, bevor Sie es erneut versuchen. Benutzeränderungen nicht automatisch zurücksetzen, fehlende Markierungen neu erstellen oder gemischte oder veraltete Berichte verwenden.

Befolgen Sie bei beibehaltenen Installationen und unterbrochenen Legacy-Bereinigungen die [Hinweise zur vorhandenen Installation](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades) des Toolkits. Recovery erfordert eine Überprüfung des genauen Projekts, der Umgebung und der Auswirkungen. Entfernen Sie eine Sperre nicht nur, weil sie alt ist oder eine unbekannte Prozesskennung enthält.

## Hilfe erhalten

Melden Sie reproduzierbare, nicht vertrauliche Toolkit-Probleme im [Toolkit-Repository](https://github.com/adobe/commerce-upgrade-toolkit/issues). Fügen Sie die Toolkit-Version, den Codierer, das Betriebssystem in die Entwicklungs-Shell, Laufzeitversionen und eine bereinigte Beschreibung des fehlgeschlagenen Schritts ein.

Fügen Sie keine Kundenquelle, Rohdaten, Geheimnisse oder vertrauliche Konfiguration hinzu. Verwenden Sie den Sicherheitsberichterstellungskanal von [Adobe](https://helpx.adobe.com/de/security/alertus.html) für vermutete Sicherheitslücken.
