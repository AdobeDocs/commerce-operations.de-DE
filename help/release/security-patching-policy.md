---
title: Sicherheits-Patching-Richtlinie
description: Erfahren Sie mehr über monatliche Adobe Commerce-Sicherheits-Patches, isolierte kritische Sicherheitskorrekturen und isolierte Sicherheits-Patches und wie Sie jedes Update anwenden.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# Sicherheits-Patching-Richtlinie

Ab Januar 2027 stellt Adobe Commerce Sicherheitskorrekturen für die einzelnen Lebenszyklusphasen der Versionen bereit:

- **Standard- oder erweiterte Unterstützung:** Kumulative monatliche Sicherheits-Patch-Versionen (`-pN`), bereitgestellt über Composer. Bei einer kritischen Sicherheitslücke mit einem hohen CVSS-Wert (Common Vulnerability Scoring System) veröffentlicht Adobe optional auch einzelne kritische Sicherheitskorrekturen.
- **Nur-Sicherheit-Übergangszeitraum:** Begrenzte, nicht kumulative isolierte Sicherheits-Patches für Adobe Commerce 2.4.4 und 2.4.5, nur während des [Nur-Sicherheit-Übergangszeitraums](lifecycle-policy.md#security-only-transitional-period) jeder Release-Zeile verfügbar, nach dem Ende der erweiterten Unterstützung. Adobe Commerce 2.4.6 erhält stattdessen nur sicherheitsrelevante `-pN` Versionen während der Übergangszeit.

## Monatliche Sicherheits-Patch-Versionen

Ab Januar 2027 veröffentlicht Adobe monatlich Sicherheits-Patches für Versionszeilen in der Standard- oder erweiterten Unterstützung als versionierte Composer-Pakete, die durch das Suffix `-pN` gekennzeichnet sind.

Diese kumulativen Versionen umfassen alle zuvor veröffentlichten Sicherheits-, Kompatibilitäts- und Qualitäts-Hotfixes für die entsprechende Release-Zeile. Kunden sollten auf die neueste Sicherheits-Patch-Version aktualisieren, um die aktuelle Sicherheitsbasislinie beizubehalten.

Sicherheits-Patches mit erweitertem Support sind nur für Adobe Commerce-Kunden verfügbar, nicht für Magento Open Source-Installationen.

Adobe Commerce 2.4.6 erhält während der Übergangszeit für reine Sicherheit weiterhin vom 1. September 2027 bis zum 31. Mai 2028 reine `-pN`-Sicherheitsversionen statt isolierter Sicherheits-Patches. Adobe bietet während dieses Zeitraums keine neuen Qualitätskorrekturen für diese Release-Reihe an, einschließlich Fehlerbehebungen für funktionale Fehler, die über den Adobe Commerce-Support eskaliert wurden.

## Isolierte kritische Sicherheitskorrekturen

Ab Januar 2027 veröffentlicht Adobe monatlich [isolierte kritische Sicherheitskorrekturen](versioning-policy.md#isolated-critical-security-fix) für die Veröffentlichungszeilen in der standardmäßigen oder erweiterten Unterstützung, wenn eine Schwachstelle einen CVSS-Wert von 9,0 oder höher hat. Die Anwendung ist optional, und die entsprechende Version `-pN` enthält jede Fehlerbehebung. Sie ersetzen nicht das Upgrade auf die neueste Version `-pN`. Während der Übergangszeit, in der nur die Sicherheit wichtig ist, erhalten Adobe Commerce 2.4.4 und 2.4.5 stattdessen isolierte Sicherheits-Patches, während 2.4.6 nur die Sicherheit betreffende `-pN` Versionen erhält.

## Isolierte Sicherheits-Patches während der Übergangszeit, die nur für die Sicherheit gilt

Ab Januar 2027 sind isolierte Sicherheits-Patches nach dem Ende der verlängerten Unterstützung nur noch für Adobe Commerce 2.4.4 und 2.4.5 während der jeweiligen [Übergangszeiträume, die nur die Sicherheit betreffen](lifecycle-policy.md#security-only-transitional-period), verfügbar.

Ein isolierter Sicherheits-Patch enthält nur den Code, der benötigt wird, um eine oder mehrere spezifische Sicherheitslücken zu beheben, und wird als spezifische Code-Diff-Datei bereitgestellt, nicht als vollständiges Composer-Paket.

In diesem Zeitraum ersetzen isolierte Sicherheits-Patches die monatlichen `-pN` Versionen für die entsprechende Release-Zeile. Sie sind nicht kumulativ: Jede Datei enthält nur die angegebenen Fehlerbehebungen, und Kundinnen und Kunden müssen alle anwendbaren Dateien in der erforderlichen Reihenfolge anwenden.

| Adobe Commerce-Versionshinweise | Ende der Übergangszeit für reine Sicherheitsmaßnahmen |
| --- | --- |
| 2.4.4 | &#x200B;31. Mai 2027 |
| 2.4.5 | &#x200B;31. Mai 2027 |

Die Übergangszeit, in der ausschließlich Sicherheitsmaßnahmen gelten, ist eine einmalige, zeitlich begrenzte Ausnahme nach dem Ende der verlängerten Unterstützung für jede geeignete Release-Zeile. Es bietet isolierte Sicherheits-Patches für Adobe Commerce 2.4.4 und 2.4.5 sowie reine Sicherheits-Patches `-pN` für 2.4.6. Keine der Versandmethoden umfasst Qualitätskorrekturen während dieses Zeitraums.

## Sicherheitsaktualisierungen anwenden

Die folgenden Verfahren gelten ab Januar 2027 entsprechend dem Support-Status Ihrer Release-Zeile.

### Versionshinweise für Standard- oder erweiterte Unterstützung

1. Überprüfen Sie den [Versionsplan](schedule.md), das Sicherheitsbulletin und die Versionshinweise für Ihre Version.

1. Führen Sie ein Upgrade auf die neueste monatliche Version `-pN` über Composer durch, indem Sie den [Anleitungen für das Sicherheits-Patch-Upgrade](../upgrade/implementation/perform-upgrade.md#example---security-patch) folgen.

1. Validieren Sie das Upgrade im Staging, bevor Sie es in der Produktion bereitstellen.

>[!NOTE]
>
>Wenn Sie ab Januar 2027 die kumulative Version `-pN` nicht sofort bereitstellen können, können Sie optional die entsprechende isolierte kritische Sicherheitskorrektur anwenden. Dieselbe Fehlerbehebung ist in dieser Version `-pN` enthalten.

### Freigabelinien in der Übergangszeit, in der nur die Sicherheit gewährleistet ist

Führen Sie für Adobe Commerce 2.4.6 ein Upgrade auf die neueste reine Sicherheitsversion `-pN` durch Composer durch. Befolgen Sie dabei die Anweisungen zum [Sicherheits-Patch-Upgrade](../upgrade/implementation/perform-upgrade.md#example---security-patch). Validieren Sie das Upgrade im Staging, bevor Sie es in der Produktion bereitstellen.

Die folgenden Anweisungen für Sicherheits-Patches gelten nur für Adobe Commerce 2.4.4 und 2.4.5:

1. **Berechtigung bestätigen.** Vergewissern Sie sich, dass sich Ihre Release-Zeile innerhalb der Übergangszeit befindet, die nur für die Sicherheit gilt.
1. **Überprüfen Sie das Sicherheitsbulletin und die Installationsanweisungen.** Identifizieren Sie betroffene Sicherheitslücken, Komponenten und alle Patch-Voraussetzungen.
1. **Baseline-Version bestätigen.** Isolierte Sicherheits-Patches werden ausschließlich anhand der neuesten Sicherheits-Patch-Version - der neuesten `-p`-Version - für die entsprechende Release-Zeile getestet. Führen Sie ein Upgrade auf diese Baseline durch, bevor Sie isolierte Patches anwenden.
1. **Überprüfen Sie die installierten Fehlerbehebungen.** Mit dem [Commerce-Versionstool](../tools/commerce-version-tool/intro.md) können Sie installierte und fehlende Patches identifizieren. Cloud-Kunden sollten auch ihre installierten [Cloud-Patches für die Commerce-Version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) überprüfen, bevor sie manuell eine Fehlerbehebung anwenden, die möglicherweise bereits enthalten ist.
1. **Alle zutreffenden fehlenden Patches nacheinander anwenden.** Folgen Sie den Installationsanweisungen und verwenden Sie die Dateien, die den installierten Komponentenversionen entsprechen. Das Anwenden nur des neuesten isolierten Patches umfasst keine früheren Fehlerbehebungen.
1. **Validieren und Bereitstellen.** Testen Sie im Staging, stellen Sie sie über Ihren normalen Änderungsprozess bereit und überprüfen Sie den resultierenden Patch-Status.

## Häufig gestellte Fragen

In den folgenden Antworten wird erläutert, wie sich die monatlichen Sicherheits-Patches, isolierten kritischen Sicherheitskorrekturen und isolierten Sicherheits-Patches unterscheiden.

### Erhalten unterstützte Versionszeilen im Jahr 2027 isolierte Sicherheits-Patches?

Anzahl Ab Januar 2027 erhalten Release-Versionen mit Standard- oder erweiterter Unterstützung stattdessen monatliche kumulative `-pN` Sicherheits-Patch-Versionen sowie optional isolierte kritische Sicherheitskorrekturen. Bis dahin bleibt die bestehende isolierte Sicherheits-Patch-Richtlinie in Kraft, wobei die Versionen dem [2026-Kalender](schedule.md) folgen.

### Wie unterscheiden sich isolierte kritische Sicherheitskorrekturen von isolierten Sicherheits-Patches?

Ab Januar 2027 bieten isolierte kritische Sicherheitskorrekturen optionale, einmalige Aktualisierungskorrekturen für Versionszeilen in der Standard- oder erweiterten Unterstützung. Die entsprechende Version `-pN` enthält diese. Sie werden nur für Schwachstellen mit einem CVSS-Wert von 9.0 oder höher veröffentlicht. Gemäß dieser Richtlinie sind isolierte Sicherheits-Patches nur für Adobe Commerce 2.4.4 und 2.4.5 während der Übergangszeiträume verfügbar, die nur für die Sicherheit gelten. Diese beiden Release-Zeilen erhalten keine neuen `-pN` Releases. Adobe Commerce 2.4.6 erhält stattdessen nur sicherheitsrelevante `-pN` Versionen während des Übergangszeitraums.

### Erhalten alle älteren Versionen isolierte Sicherheits-Patches?

Anzahl Ab Januar 2027 wird die Berechtigung auf Adobe Commerce 2.4.4 und 2.4.5 während der Übergangszeiträume beschränkt, in denen nur die Sicherheit veröffentlicht wurde, nachdem die erweiterte Unterstützung für jede Release-Zeile endet.

### Kann ich auf eine kumulative Version warten, anstatt isolierte Sicherheits-Patches anzuwenden?

Für Adobe Commerce 2.4.4 und 2.4.5 werden Fehlerbehebungen während des Übergangszeitraums, in dem nur die Sicherheit gewährleistet ist, über isolierte Sicherheits-Patches und nicht über monatliche kumulative `-pN` Versionen bereitgestellt. Gehen Sie nicht davon aus, dass eine spätere kumulative Version diese Fehlerbehebungen für eine der beiden Versionen enthält. Wenden Sie alle anwendbaren isolierten Sicherheits-Patches an oder aktualisieren Sie auf eine unterstützte Version. Adobe Commerce 2.4.6 erhält stattdessen nur sicherheitsrelevante `-pN` Versionen während des Übergangszeitraums.

### Erweitert die Anwendung isolierter Sicherheits-Patches den Lebenszyklus meiner Release-Reihe?

Anzahl Durch das Anwenden von Patches wird das veröffentlichte Enddatum nicht geändert. Isolierte Sicherheits-Patch-Versionen enden am Ende der Übergangszeit, die nur für die Sicherheit gilt.

### Beseitigt diese Änderung Hotfixes für Notfälle?

Anzahl Notfall-Hotfixes sind ein separater Patch-Typ, der von der [Adobe Commerce-Versionsrichtlinie](versioning-policy.md#hotfix) geregelt wird. Diese Änderung betrifft die Bereitstellung geplanter Sicherheits-Updates.

## Verwandte Ressourcen

- [Adobe Commerce-Lebenszyklusrichtlinie](lifecycle-policy.md)
- [Adobe Commerce-Veröffentlichungsrichtlinie](versioning-policy.md)
- [Patch-Veröffentlichungszeitplan](schedule.md)
- [Commerce-Versionstool](../tools/commerce-version-tool/intro.md)
- [Adobe-Sicherheitsbulletins und -ratgeber](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
