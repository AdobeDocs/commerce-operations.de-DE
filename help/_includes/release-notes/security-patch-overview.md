---
source-git-commit: 0fa8a885d45d7b1565461de3a74aa619f22fa988
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 0%
---
# Über Adobe Commerce-Sicherheits-Patch-Versionen

**Sicherheits-Fehlerbehebung**: Eine Software-Code-Änderung, die ein identifiziertes Sicherheitsproblem behebt und erwartete Ergebnisse in einem betroffenen Produktbereich liefert. Diese Korrekturen sind im Allgemeinen abwärtskompatibel.

**Sicherheitsverbesserung**: Eine Softwareverbesserung oder Konfigurationsänderung, um die Sicherheit innerhalb der Anwendung proaktiv zu verbessern. Mit diesen Sicherheitsverbesserungen werden Sicherheitsrisiken behoben, die sich auf den Sicherheitszustand der Adobe Commerce-Anwendung auswirken, aber möglicherweise abwärtsinkompatibel sind.

Mit Sicherheits-Patch-Versionen können Sie Ihre Site sicherer halten, ohne zusätzliche Qualitätskorrekturen und Verbesserungen anzuwenden, die in einer vollständigen Patch-Version enthalten sind. Sicherheits-Patch-Versionen werden mit &quot;-pN“ angehängt, wobei N die inkrementelle Patch-Version ist, die mit 1 beginnt (z. B. 2.3.5-p1). Sicherheits-Patch-Versionen können auch Hotfixes enthalten, die zur Behebung kritischer Probleme erforderlich sind, die die Adobe Commerce-Anwendung betreffen.

Sicherheits-Patch-Versionen können auch Compliance-bezogene Änderungen enthalten, die erforderlich sind, um sicherzustellen, dass die Adobe Commerce-Anwendung die Compliance-Anforderungen erfüllen kann. Diese Änderungen können abwärtsinkompatible Änderungen mit sich bringen und sind erforderlich, um sicherzustellen, dass alle unterstützten Release-Zeilen konform bleiben.

Jede Sicherheits-Patch-Version basiert auf der vorherigen vollständigen Patch-Version. Es enthält Qualitäts- und Sicherheitskorrekturen aus früheren Patch-Versionen sowie Sicherheitskorrekturen, die zwischen der vorherigen vollständigen Patch-Version und der Sicherheits-Patch-Version erstellt wurden.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Isolierte kritische Sicherheitskorrektur

Eine isolierte Fehlerbehebung bei kritischen Sicherheitsrisiken ist eine zielgerichtete, nicht kumulative Fehlerbehebung, die ein einziges Sicherheits-Update für eine kritische Sicherheitslücke mit einer hohen gemeinsamen Schwachstellenbewertung (Common Vulnerability Scoring System, CVSS) enthält. Ab Januar 2027 werden diese Fehlerbehebungen in Adobe monatlich für Versionshinweise in der Standard- oder erweiterten Unterstützung veröffentlicht, jedoch nur, wenn solche Sicherheitslücken bestehen. Sie können sie verwenden, wenn Sie die vollständige Version `-pN` nicht sofort bereitstellen können. Eine Korrektur behebt nur die angegebene Sicherheitslücke und ersetzt nicht das Upgrade auf die neueste kumulative `-pN`-Version. Sie gilt nur für die unmittelbar vorangehende Version `-p` für dieselbe Versionszeile.

Während der Übergangszeit, in der nur die Sicherheit wichtig ist, erhalten Adobe Commerce 2.4.4 und 2.4.5 stattdessen isolierte Sicherheits-Patches. Adobe Commerce 2.4.6 erhält reine Sicherheitsversionen `-pN` ohne neue Qualitätskorrekturen.

## Isolierter Sicherheits-Patch

Isolierte Sicherheits-Patches sind nicht kumulative, eigenständige Patch-Dateien, die Fehlerbehebungen nur für eine oder mehrere Sicherheitslücken enthalten, ohne zusätzliche Funktionsaktualisierungen oder Sicherheitsänderungen.


Ab Januar 2027 veröffentlicht Adobe isolierte Sicherheits-Patches nur für Adobe Commerce 2.4.4 und 2.4.5, nachdem jede Versionszeile in den [Übergangszeitraum, der nur für die Sicherheit gilt](/help/release/lifecycle-policy.md#security-only-transitional-period), eintritt. Release-Versionen in Standard- oder erweiterter Unterstützung erhalten stattdessen monatliche kumulative Sicherheits-Patch-Versionen. Details zu den Sicherheitslücken finden Sie im zugehörigen Sicherheitsbulletin, das auf einen Knowledgebase-Artikel (KB) mit Anleitungen zur Anwendung des Patches und zusätzlichen Informationen verweist.

Um einen isolierten Sicherheits-Patch anwenden zu können, müssen Kunden für ihre Release-Zeile das neueste Sicherheits-Patch-Release (die neueste Version `-p`) verwenden, da isolierte Sicherheits-Patches ausschließlich mit dieser Version getestet werden.

Unter [Adobe-Sicherheitsbulletins und -ratgeber](https://www.adobe.com/trust/security/bulletins-and-advisories.html) finden Sie die neuesten für Adobe Commerce verfügbaren Sicherheitsaktualisierungen.
