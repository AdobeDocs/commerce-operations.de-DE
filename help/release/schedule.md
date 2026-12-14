---
title: Patch-Veröffentlichungszeitplan
description: Erfahren Sie, wann Adobe die Veröffentlichung monatlicher Sicherheits-Patches, isolierter wichtiger Sicherheitskorrekturen und anderer Patches für jede unterstützte Adobe Commerce-Release-Reihe plant.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# Patch-Veröffentlichungszeitplan

Adobe ist stets bestrebt, ein ausgewogenes Verhältnis zwischen einfachen und vorhersehbaren Produkt-Upgrades und einer schnelleren Bereitstellung von Verbesserungen für Early Adopters zu finden (siehe [Versionierungsrichtlinie](versioning-policy.md)).

In diesem Zeitplan sind Termine für die Ankündigung der Veröffentlichung von [Patches](versioning-policy.md#patch-release) durch Adobe für jede unterstützte Versionszeile der Adobe Commerce PHP-Kernanwendung festgelegt. Patch-Versionen bieten die Möglichkeit, die Kern-Code-Basis zu aktualisieren, um Ihre Plattform sicher, zuverlässig und leistungsfähig zu halten.

>[!NOTE]
>
>Weitere Informationen zu neuen Funktionen, zur Cloud-Infrastruktur und zu Erweiterbarkeitsversionen finden Sie in der [Versionsdokumentation zu Adobe Commerce Services](https://experienceleague.adobe.com/de/docs/commerce/user-guides/release-information/release-notes-all).

Zusätzlich zu den auf dieser Seite aufgelisteten geplanten Qualitäts-, Sicherheits- und Beta-Patches bietet Adobe über das [Qualitäts-Patches-Tool](../tools/quality-patches-tool/usage.md) Zugriff auf [einzelne Patches](versioning-policy.md#individual-patch). Mit dem Tool können Sie allgemeine Informationen über alle einzelnen Patches, die für die installierte Version von Adobe Commerce verfügbar sind, anwenden, zurücksetzen und anzeigen.

Adobe Commerce-Patch-Versionen werden auf der Grundlage der folgenden Richtlinien veröffentlicht:

- **Isolierte kritische Sicherheitskorrekturen**- Ab Januar 2027 veröffentlicht Adobe monatlich [isolierte kritische Sicherheitskorrekturen](versioning-policy.md#isolated-critical-security-fix) für Veröffentlichungszeilen bei Standard- oder erweiterter Unterstützung. Adobe stellt diese Fehlerbehebungen **nur in Monaten aus, wenn kritische Schwachstellen mit einem hohen Common Vulnerability Scoring System (CVSS)-Wert behoben werden müssen**. In Monaten werden keine isolierten kritischen Sicherheitskorrekturen ohne solche Sicherheitslücken veröffentlicht. Um sicherzustellen, dass kritische Sicherheitslücken so schnell wie möglich behoben werden können, veröffentlicht Adobe diese isolierten Fehlerbehebungen zusätzlich zu den kumulativen Sicherheits-„p“-Versionen. Kunden können sie umgehend um vorläufigen Schutz bitten, während sie sich auf die Installation der vollständigen kumulativen Sicherheitsversion vorbereiten.

- **Isolierter Sicherheits-Patch**- Ab Januar 2027 werden einzelne, nicht kumulative [Sicherheits-Patches](versioning-policy.md#isolated-security-patch) nur für Adobe Commerce 2.4.4 und 2.4.5 während der jeweiligen [Nur-Sicherheit-Übergangszeiträume](lifecycle-policy.md#security-only-transitional-period) veröffentlicht, nachdem der Support verlängert wurde. Diese Patches bieten eingeschränkte Sicherheitskorrekturen und enthalten keine Qualitätskorrekturen. Kunden müssen für ihre Release-Zeile die neueste Sicherheits-Patch-Version (die neueste Version `-p`) verwenden, da isolierte Sicherheits-Patches ausschließlich mit dieser Version getestet werden.

- **Sicherheits-Patches**—Ab Januar 2027 werden [Sicherheits-Patches](versioning-policy.md#security-patch-release) (`-p` Versionen) monatlich für alle Adobe Commerce-Versionshinweise im [Standard- oder erweiterten Support](lifecycle-policy.md) veröffentlicht. Diese kumulativen Patches enthalten alle zuvor veröffentlichten Sicherheits-, Kompatibilitäts- und Qualitäts-Hotfixes für die entsprechende Release-Zeile. Um sicherzustellen, dass kritische Sicherheitslücken so schnell wie möglich behoben werden können, veröffentlicht Adobe zusätzlich zu den kumulativen Sicherheits-Patches (falls zutreffend) isolierte kritische Sicherheitskorrekturen.

- **Patch** - Ein vollständiger [Patch](versioning-policy.md#patch-release) für die Adobe Commerce 2.4.x LTS-Release-Reihe (3 Jahre Support-Zeitraum) wird jährlich veröffentlicht.


- **Beta-Patches**—Ein [Beta-Patches](versioning-policy.md#beta-patch-release) für die Adobe Commerce 2.4.x LTS-Release-Reihe wird jährlich veröffentlicht.

Einzelheiten finden Sie in den folgenden Kalendern. Versionen im Rahmen der bestehenden Richtlinie folgen dem Kalender 2026. Im November oder Dezember 2026 wurden keine isolierten Sicherheits-Patches veröffentlicht. Der Kalender 2027 zeigt die monatliche `-pN`-Kadenz, die im Januar 2027 beginnt.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![Adobe Commerce-Veröffentlichungskalender für 2026 mit Sicherheits-Patches und isolierten Sicherheits-Patches nach Monat, ohne isolierte Sicherheits-Patches, die im November oder Dezember veröffentlicht wurden. Es folgt eine Tabelle mit denselben Informationen.](../assets/release/release-calendar.png)

+++Kalender 2026 als Tabelle anzeigen

| Veröffentlichungsdatum | -Version | Sicherheitspatches | Isolierte Sicherheits-Patches |
| --- | --- | --- | --- |
| Januar | Keine | Keine | Keine veröffentlicht |
| Februar | Keine | Keine | Keine veröffentlicht |
| &#x200B;10. März | 2.4.9-Beta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | Keine |
| &#x200B;14. April | Keine | Keine | Keine veröffentlicht |
| &#x200B;12. Mai | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | Keine |
| &#x200B;9. Juni | Keine | Keine | Keine geplant |
| &#x200B;14. Juli | Keine | Keine | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| &#x200B;11. August | Keine | Keine | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| &#x200B;8. September | Keine | Keine | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| &#x200B;13. Oktober | 2.4.10-Alpha | Keine | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| &#x200B;10. November | Keine | Keine | Es wurden keine isolierten Sicherheits-Patches veröffentlicht. |
| &#x200B;8. Dezember | Keine | Keine | Es wurden keine isolierten Sicherheits-Patches veröffentlicht. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![Versionskalender für Adobe Commerce 2027 mit monatlichen Sicherheits-Patches, optionalen isolierten kritischen Sicherheitskorrekturen und isolierten Sicherheits-Patches für 2.4.4 und 2.4.5. Es folgt eine Tabelle mit denselben Informationen.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>Adobe Commerce `2.4.6-p24` im September und `2.4.6-p25` im Oktober sind reine Sicherheitsversionen und bieten keine neuen Qualitätskorrekturen. Die Übergangszeit für 2.4.6 „Nur Sicherheit“ erstreckt sich vom 1. September 2027 bis zum 31. Mai 2028.

+++Kalender 2027 als Tabelle anzeigen

Es können isolierte kritische Sicherheitskorrekturen veröffentlicht werden, sofern sie für Versionszeilen im Standard- oder erweiterten Support gelten.

| Veröffentlichungsdatum | -Version | Sicherheitspatches | Isolierte Sicherheits-Patches | Isolierte kritische Sicherheitskorrekturen |
| --- | --- | --- | --- | --- |
| &#x200B;12. Januar | Keine | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | Falls zutreffend |
| &#x200B;8. Februar | Keine | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | Falls zutreffend |
| &#x200B;9. März | Keine | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | Falls zutreffend |
| &#x200B;13. April | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | Falls zutreffend |
| &#x200B;11. Mai | Keine | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 | Falls zutreffend |
| &#x200B;8. Juni | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | Keine | Falls zutreffend |
| &#x200B;13. Juli | Keine | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | Keine | Falls zutreffend |
| &#x200B;10. August | Keine | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | Keine | Falls zutreffend |
| &#x200B;14. September | Keine | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | Keine | Falls zutreffend |
| &#x200B;12. Oktober | Keine | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | Keine | Falls zutreffend |
| &#x200B;9. November | Keine | Keine | Keine | Falls zutreffend |
| &#x200B;14. Dezember | Keine | Keine | Keine | Falls zutreffend |

+++

>[!ENDTABS]

>[!NOTE]
>
>Patches für erweiterten Support sind nur für Adobe Commerce-Kunden bei den Versionshinweisen unter „Erweiterter Support“ verfügbar. Ab Januar 2027 stehen isolierte Sicherheits-Patches in der [Übergangszeit, in der nur Sicherheit verfügbar ist](lifecycle-policy.md#security-only-transitional-period), nur für Adobe Commerce-Kunden auf Release-Zeilen zur Verfügung.

## Benachrichtigungskanäle für Veröffentlichung

Adobe benachrichtigt Kunden über neue Patch-Versionen über die folgenden Kanäle:

- [Adobe-Sicherheitsbulletins und -ratgeber](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- E-Mail
- Warnhinweise im Produkt

>[!NOTE]
>
> Die Veröffentlichungstermine für alle Nebenversionen, Patches und Sicherheitsversionen sowie das Ende des regulären Supports finden Sie unter [Veröffentlichte Versionen](/help/release/versions.md).
