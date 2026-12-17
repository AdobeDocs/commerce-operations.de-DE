---
title: Überblick über das Commerce Upgrade Toolkit
description: Erfahren Sie, wie das Commerce Upgrade Toolkit Entwickelnden hilft, genehmigte Adobe Commerce-Upgrades mit GitHub Copilot oder Claude Code zu planen, zu bewerten und auszuführen.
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
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce Upgrade-Toolkit

>[!NOTE]
>
>Das Commerce Upgrade Toolkit befindet sich derzeit in der Beta-Phase. Funktionen, Befehle und Verhalten können sich vor der allgemeinen Verfügbarkeit ändern.

Das Commerce Upgrade Toolkit bietet KI-geführte, von Entwicklern genehmigte Workflows für das Upgrade von Adobe Commerce auf Cloud-Infrastrukturen (PaaS). Verwenden Sie den GitHub-Copilot oder Claude-Code, um die Kompatibilität zu bewerten, Upgrade-Schritte zu planen, vorgeschlagene Änderungen zu überprüfen und ein Bereitstellungs-Runbook vorzubereiten.

Das Commerce Upgrade Toolkit verwendet das [Upgrade-Kompatibilitäts-Tool](../upgrade-compatibility-tool/overview.md) (UCT), um Ihr Projekt zu bewerten, und führt Sie dann durch die Planung und Anwendung des Upgrades.

Das Toolkit funktioniert mit einem bestehenden Commerce-Checkout für lokale oder Entwicklungsprojekte. Sie unterstützt Versionsaktualisierungen, nicht die Erweiterungsentwicklung für Adobe Commerce as a Cloud Service (SaaS).

>[!NOTE]
>
>Sichern Sie vor dem Upgrade Ihre lokale Datenbank und die Datei `app/etc/env.php`. Verwenden Sie das Toolkit in einer lokalen oder Entwicklungsumgebung ohne Produktionszugriff oder Anmeldeinformationen. KI-generierte Pläne, Berichte und erfolgreiche Scans sind kein Beweis für Kompatibilität oder Produktionsbereitschaft. Überprüfen und genehmigen Sie die Umgebung, den Upgrade-Plan und die genauen Änderungen vor der Ausführung.

## Für wen ist dieser Leitfaden geeignet?

Dieses Handbuch richtet sich an Entwickelnde und Integratoren, die Adobe Commerce in der Cloud-Infrastruktur betreuen und mit Composer, Commerce-Befehlszeilen-Tools und der Entwicklungsumgebung ihres Projekts vertraut sind.

## Was das Toolkit bietet

| Funktion | Beschreibung |
| --- | --- |
| Prüfung der Vereinbarkeit | Die erste Phase von `/upgrade-hop`. Erstellt eine schreibgeschützte HTML-Bewertung der Kernkomponenten, Services, PHP, Drittanbietererweiterungen und Patch-Kompatibilität mit hohen, Medium- oder kleinen Komplexitätsbewertungen. |
| Upgrade-Planung | Wandelt die Bewertung in eine geordnete, abhängigkeitsbewusste Aufgabenliste und eine Upgrade-Roadmap um. Planung autorisiert nichts. |
| Hopfenanalyse | Sammelt Ergebnisse des Upgrade-Kompatibilitäts-Tools (UCT) für die Zielgruppe, klassifiziert sie und erstellt einen Pre-Hop-Bericht mit Risiken und Blockern. |
| Ausführung genehmigt | Wendet separat genehmigte Änderungen nacheinander mit `/upgrade-hop-execute` an, validiert die Änderungen und zeichnet die Ergebnisse auf. |
| Bereitstellungsvorbereitung | Die letzte Phase von `/upgrade-hop-execute`. Überprüft die Bereitschaft und erstellt ein von Benutzern betriebenes Bereitstellungs-Runbook. Das Toolkit wird nicht bereitgestellt. |
| Status und Hilfe | `/upgrade-help` zeigt an, wo Ihr Upgrade steht, den genauen nächsten Befehl und beantwortet Anleitungsfragen. Es ist schreibgeschützt. |
| Service-Anforderungs-Upgrades | `/upgrade-hop --require mariadb=10.6` findet die niedrigste Version, die eine Service-Anforderung erfüllt. |
| Sicherheitsschleuse | Scannt KI-generierte Code-Änderungen, bevor sie angewendet werden, und erfordert eine typisierte menschliche Genehmigung für sensible Änderungen. |

## Die Beziehung des Toolkits zur UCT

Das [Upgrade-Kompatibilitäts-Tool](../upgrade-compatibility-tool/overview.md) (UCT) analysiert installierte Module und den Kern-Code im Vergleich zu einer Commerce-Zielversion. Das Commerce Upgrade Toolkit verwendet UCT-Beweismittel als Teil eines umfassenderen Bewertungs-, Analyse- und Validierungs-Workflows. Es ersetzt nicht UCT.

Das Toolkit-Setup installiert UCT nicht. Wenn bei der Ausführung der Bewertung das UCT fehlt, kann der Agent eine eigenständige Kopie im `var/commerce-upgrade/uct-standalone`-Verzeichnis des Projekts installieren, jedoch erst, nachdem Sie die genauen Befehle genehmigt haben.

Eine vollständige Kompatibilitätsbewertung erfordert eine funktionierende ausführbare UCT-Datei, erfolgreiche erforderliche Scans und eine unterstützte Normalisierung der erfassten Ergebnisse. Die in der Planungsphase erstellte Aufgabenliste stellt keine Kompatibilitätsbewertung dar. Siehe [Bekannte Einschränkungen](limitations.md#compatibility-evidence).

## Schlüsselbegriffe {#key-terms}

| Begriff | Definition |
|---|---|
| hüpfen | Ein Upgrade von Ihrer aktuellen Version [!DNL Commerce] auf die nächste Version, für die das Toolkit gilt. Ein Schritt umfasst die Bewertung, Planung, Analyse, Genehmigung, Ausführung und Validierung. |
| Zwischenversion | Eine Version zwischen Ihrer aktuellen Version und Ihrer Zielversion. Wenn ein direktes Upgrade nicht möglich ist, können Sie eine Zwischenversion bestätigen, und das Toolkit führt zuerst einen Schritt dafür aus. |
| Suchergebnisse | Die Ausgabe des [Upgrade-Kompatibilitäts-Tools](../upgrade-compatibility-tool/overview.md) (UCT), das das Toolkit liest, um Ihr Projekt zu bewerten. |
| In Quarantäne befindliche Suche | Ein Scan-Ergebnis, das vom Toolkit beiseite gelegt wird, da es nicht automatisch klassifiziert werden kann. Sie müssen sie überprüfen, bevor Sie fortfahren. |
| Klumpen | Eine Gruppe verwandter Aufgaben, die das Toolkit zusammen validiert. Verwenden Sie `--chunk=N`, um den Vorgang an einem bestimmten Chunk fortzusetzen. |
| Abgrenzungsposten | Eine Aufgabe, die Sie auf einen späteren Zeitpunkt oder nach der Bereitstellung verschieben. Lösen Sie vor der Bereitstellung alle zurückgestellten Elemente auf oder genehmigen Sie sie. |
| Bereitstellungs-Runbook | Eine schrittweise Anleitung, die Ihr Team befolgt, um das aktualisierte Projekt bereitzustellen. Das Toolkit erstellt das Runbook, stellt Ihr Projekt jedoch nicht bereit. |

## Erste Schritte

1. Überprüfen Sie die Voraussetzungen und [installieren Sie das Toolkit](installation.md) von Ihrem Host-Terminal (macOS, Linux oder WSL) oder in Ihrem Linux-Entwicklungs-Container.
1. Öffnen Sie denselben Commerce-Checkout in GitHub Copilot oder Claude Code.
1. `/upgrade-hop` im Agent-Chat ausführen. Der erste Durchlauf beginnt mit einer schreibgeschützten Kompatibilitätsbewertung. Führen Sie sie für jede nächste Phase erneut aus: Planen Sie und dann Analysieren.
1. Überprüfen Sie die Ergebnisse, bevor Sie `/upgrade-hop-execute` ausführen, um genehmigte Änderungen anzuwenden.

Siehe Workflow für die [Nutzung und Aktualisierung](usage.md) für Befehle, Beispiele, Eingabeaufforderungen in natürlicher Sprache und ein Workflow-Diagramm.

Wenn die Live-Erkennung noch nicht genehmigt oder verfügbar ist, kann `/upgrade-hop` eine vorläufige Roadmap im Chat aus bekannten, nicht geheimen Eingaben bereitstellen. Es führt keine Projektbefehle aus und schreibt den Projektstatus nicht ohne die erforderlichen Genehmigungen. Eine vorläufige Roadmap stellt keine Autorisierung zur Ausführung eines Upgrades dar. Siehe [Planung ohne Live-Erkennung](usage.md#planning-without-live-discovery).

## Handbücher in diesem Abschnitt

| Handbuch | Beschreibung |
| --- | --- |
| [Installation und Einrichtung](installation.md) | Anforderungen an die Entwicklungsumgebung, CLI-Installation, Agenteneinrichtung, Überprüfung und Aktualisierungen. |
| [Nutzungs- und Upgrade-Workflow](usage.md) | Bewertung, Planung, Sprunganalyse, genehmigte Ausführung, Aufforderung in natürlicher Sprache, Genehmigungen, Berichte und Bereitstellungsvorbereitung. |
| [Fehlerbehebung](troubleshooting.md) | Installation, Umgebung, UCT-Nachweis und Recovery mit unterbrochenem Update. |
| [Bekannte Einschränkungen und Überlegungen](limitations.md) | Plattformgrenzen, unvollständige Bewertungen, Genehmigungen, Datenverarbeitung und vom Menschen gesteuerte Vorgänge. |

## Ressourcen und Feedback

- [Commerce Upgrade Toolkit-Repository](https://github.com/adobe/commerce-upgrade-toolkit)
- [Überblick über den Commerce-Upgrade-Prozess](../overview.md)
- [Runbook aktualisieren](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Einrichtungshandbuch für das Toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [Melden eines Toolkit-Problems](https://github.com/adobe/commerce-upgrade-toolkit/issues)

Geben Sie keinen Kundencode, Anmeldeinformationen, persönliche Daten oder vertrauliches Material in öffentlichen Ausgaben an. Melden Sie vermutete Sicherheitslücken über den Sicherheitsberichtskanal von [Adobe](https://helpx.adobe.com/de/security/alertus.html).
