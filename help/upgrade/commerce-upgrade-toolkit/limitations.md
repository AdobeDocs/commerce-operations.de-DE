---
title: Einschränkungen und Überlegungen zum Commerce Upgrade-Toolkit
description: Machen Sie sich mit Plattformunterstützung, UCT-Beweisanforderungen, Datenverarbeitung und vom Menschen kontrollierten Vorgängen vertraut, bevor Sie das Commerce Upgrade Toolkit verwenden.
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
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# Bekannte Einschränkungen und Überlegungen

Überprüfen Sie diese Grenzen, bevor [Sie](installation.md) oder [ein Upgrade starten](usage.md). Das Toolkit unterstützt Entwickler. Es zertifiziert keine Kompatibilität, ersetzt keine menschliche Überprüfung und automatisiert keine Produktionsbereitstellung.

## Unterstützter Umfang

- Mit dem Commerce Upgrade Toolkit können Sie ein vorhandenes Adobe Commerce on Cloud Infrastructure (PaaS)-Projekt von einer Adobe Commerce-Version auf eine andere aktualisieren. Sie ist kein Tool für die Entwicklung von Adobe Commerce as a Cloud Service (SaaS)-Erweiterungen.
- Für das Setup sind Node.js 22 oder höher und ein Commerce-Checkout mit Schreibzugriff erforderlich. Es läuft unter Linux, auf macOS oder unter Windows über Windows Subsystem für Linux (WSL). Das native Windows-Setup wird nicht unterstützt. Sie können Setup von Ihrem Host-Terminal aus oder im Linux-Entwicklungs-Container des Projekts ausführen.
- In macOS stützt sich die Einrichtung auf inode-basierte `/.vol`-Pfade (Volfs). Wenn sich Ihr Projekt auf einem Netzwerk- oder externen Volume befindet, auf dem diese Pfade nicht aufgelöst werden, wird die Einrichtung mit einem Fehler beendet und nicht mit einem unsicheren Fallback. Verwenden Sie ein lokales Volume oder das temporäre Linux-Container-Fallback, wie im [Toolkit-Setup-Handbuch](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container) beschrieben.
- Der Projektpfad und seine übergeordneten Verzeichnisse dürfen keine symbolischen Links enthalten. Auf macOS sind Systempfade wie `/var`, `/tmp` und `/etc` symbolische Links. Verwenden Sie `cd -P`, um den echten Pfad aufzulösen.
- Plug-in-Versionen vor 1.0.9 lehnen macOS-Hosts ab.
- Die Beweisveröffentlichung erfordert auch unterstützte Dateisystemfunktionen, einschließlich verzeichnisbezogener Vorgänge und Ordnersynchronisierung. Nicht unterstützte Funktionen blockieren den Workflow, anstatt ein unsicheres Fallback zu verwenden.
- Die macOS-Unterstützung wurde nicht von einer unabhängigen Stelle überprüft, und die Dauerhaftigkeit der Dateisynchronisierung nach einem Stromausfall ist schwächer als unter Linux.
- Verwenden Sie nur eine lokale oder Entwicklungsumgebung ohne Produktionszugriff oder Anmeldeinformationen. Führen Sie setup nicht als root aus.

## Kompatibilitätsnachweis

Eine vollständige Bewertung erfordert einen funktionierenden UCT, erfolgreiche erforderliche Aufnahmen und unterstützte Normalisierungen. Die Bewertungsphase von `/upgrade-hop` führt einen UCT-Scan mit `--ignore-current-version-compatibility-issues` oder ein Baseline- und Ziel-Scan-Paar aus, wenn der installierte UCT diese Option nicht unterstützt. Bei einem Versionsprüfungsvorgang, einer Installation, einer Aufgabenliste oder einem generierten Bericht handelt es sich nicht um eine abgeschlossene Überprüfung.

Erweiterungs- und Patch-Zeilen von Drittanbietern hängen von separat genehmigten Schritten ab. Wenn Sie die Composer-Auflösung oder den Patch-Probelauf-Baum ablehnen, zeigen die betroffenen Zeilen **Nicht bewertet**. PHP Compatibility benutzt PHPStan für die PHP-Zielversion; Magento2 PHPCS ist ein Remediation-Gate, nicht der PHP Compatibility Scanner.

Die aktuellen Normalisiereradapter decken die dokumentierten Diagnosen zum Entfernen der Methode `MC-43` und zum Verwerfen der Klasse `W-083` ab. Andere Schemata oder Diagnosen erfordern eine Überprüfung durch einen Mitarbeiter und Unterstützung durch einen Adapter. In Quarantäne befindliche Datensätze werden weiterhin als Blocker gezählt, keine einwandfreie Konsistenzrechnung. Überprüfen Sie die [aktuellen Sicherheitshinweise](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) des Toolkits, wenn Sie eine andere Toolkit-Version verwenden.

Wenn die UCT nicht ausgeführt wurde, zeigt der Bericht **UCT: Nicht versucht** anstelle eines Fehlers an. Unvollständige Berichte müssen nicht verfügbare Beweise als **Nicht bewertet** identifizieren, nicht verfügbare Zählungen als `null` anstatt als Null beibehalten und bekannte Quarantäne-Blocker beibehalten. Fehlgeschlagene oder nicht unterstützte Beweise kennzeichnen keinen analysierten, abgeschlossenen oder zur Ausführung bereiten Sprung.

## Zulassungen und vom Menschen überwachte Vorgänge

- Überprüfen Sie Umgebung, Bewertung, nächste Zielgruppe und Scanumfang vor der Analyse. Das Toolkit empfiehlt eine Zielgruppe, wählt aber nie eine für Sie aus.
- Exakte Änderungen vor der Ausführung separat genehmigen. Weder ein Bericht noch eine frühere Planfeststellung gestattet die Anwendung von Fehlerkorrekturen. Eine Anfrage in einfacher Sprache ist keine Genehmigung. Sensible Änderungen erfordern eine eingegebene `APPROVE`-Phrase, die Sie selbst eingeben.
- Sichern Sie vor jedem Hop Ihre lokale Datenbank und die Datei `app/etc/env.php`, einschließlich des Verschlüsselungsschlüssels.
- Änderungen an Hauptkomponenten und Anbietern werden gekennzeichnet und nicht als automatische Korrekturen angewendet. Frontend-Analyse erzeugt eine Prüfliste anstelle von automatischen Design-Bearbeitungen.
- Die Produktionsbereitstellung, Infrastrukturänderungen und Vorgänge mit Verschlüsselungsschlüsseln werden weiterhin vom Menschen gesteuert.
- Schließen Sie einen genehmigten Schritt ab und validieren Sie ihn, bevor Sie den nächsten analysieren. Die Bereitstellungsphase von `/upgrade-hop-execute` erfordert abgeschlossene Hops und aufgelöste oder abgezeichnete verzögerte Elemente.

## Sicherheits-Gate und Quellanalyse

- Das Security Gate scannt vorgeschlagene Code-Änderungen mit [!DNL Semgrep] Regeln. Diese Regeln stimmen mit Code-Mustern überein, sodass sie Folgendes nicht erkennen:

  - Daten, die Dateien durchfließen.
  - Fehlende Zugriffssteuerungsprüfungen für GraphQL- oder SOAP-Deklarationen.
  - Eine fehlende `ADMIN_RESOURCE`.

  Das Toolkit richtet keine [!DNL Psalm]-Farbanalysen ein, mit denen nicht vertrauenswürdige Eingaben durch Ihren Code verfolgt werden. Um sie zu verwenden, konfigurieren Sie [!DNL Psalm] selbst. Siehe [Sicherheitsanalyse in Psalm](https://psalm.dev/docs/security_analysis/).

- Das Gate scannt die vorgeschlagenen Dateien, nicht das umliegende Projekt. Fehlende Scanner, PHPCS oder PHPUnit werden nie als bestanden gezählt.
- Befunde, die bereits vor einer Änderung in identischen Zeilen vorhanden waren, werden als bereits vorhanden angezeigt und blockieren keine nicht verwandte Bearbeitung. Neuer oder bearbeiteter Code wird immer aktiviert.
- Validierungseinträge werden im Projekt gespeichert. Das Gate lehnt unvollständige Einträge ab, kann aber nicht beweisen, dass ein Mensch sie getippt hat. Den Schreibzugriff des Agenten von den Security-Gate-Einträgen fernhalten.
- Das Toolkit stellt keinen MCP-Server bereit. Projektdateien werden direkt gelesen und durchsucht. Überprüfen Sie Ihre eigenen globalen IDE- und MCP-Einstellungen, da das Toolkit die Home-Directory-Konfiguration nie liest oder ändert.

## Entwickleranmeldeinformationen in Docker-Umgebungen

Warden, Markshust und DDEV können den Host Composer `auth.json` und einen weitergeleiteten SSH-Agenten in den PHP-Container einbinden. Dies sind Anmeldedaten für die Entwicklung. Code, der im Container ausgeführt wird, z. B. UCT-, PHPCS-, PHPUnit- und Composer-Plug-ins, kann diese technisch erreichen. Das Toolkit liest, listet oder druckt diese Bereitstellungen nie und verwendet feste schreibgeschützte Composer-Abfragen.

Verwenden Sie eine lokale Instanz oder Entwicklungsinstanz und bewahren Sie produktionsfähige Schlüssel aus dem SSH-Agenten auf, der an ihn weitergeleitet wird. Wenn Sie dieses Risiko nicht akzeptieren können, führen Sie die Schritte selbst mit dem [Runbook für das Upgrade](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md) aus.

## Datenverarbeitung und Berichte

Berichte sind lokale Dateien im Commerce-Projekt, kein gehosteter Bewertungs-Service. Überprüfen der Inhalte, bevor sie freigegeben oder der Quell-Code-Verwaltung hinzugefügt werden. Bewahren Sie den Kunden-Code, die Anmeldeinformationen, personenbezogenen Daten, Rohdaten und die vertrauliche Konfiguration von öffentlichen Problemen und der Dokumentation fern.

Der Bewertungsbericht ist nur HTML. Die Konvertierung in PDF oder DOCX erfolgt per Bedienung. Das Toolkit zeichnet auch ein Auditprotokoll von Pfaden und Hashes, nie Quellcode, in `.commerce-upgrade/audit-log.jsonl` auf. Erfolgreiche Scans und Berichte stellen keine Sicherheit, Kompatibilität oder Produktionsbereitschaft her.

Die Dateiveröffentlichung ist keine Transaktion über alle Artefakte hinweg. Nach dem Schreiben einiger Dateien kann ein Fehler auftreten. Überprüfen Sie den Arbeitsbereich und befolgen Sie die [Wiederherstellungsanleitungen](troubleshooting.md#interrupted-updates-or-publication), anstatt gemischte oder veraltete Beweise zu verwenden.

## Lizenzierung und Support

Das Toolkit ist unter [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE) lizenziert. Die Lizenz erstreckt sich nicht auf Adobe Commerce oder externe KI-Services und legt keine Bedingungen für gehostete Services oder Support-Verpflichtungen fest.

Aktuelle Verhaltens- und versionsspezifische Anleitungen finden Sie im [Toolkit-Repository](https://github.com/adobe/commerce-upgrade-toolkit).
