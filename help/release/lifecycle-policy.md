---
title: Lebenszyklusrichtlinie für Software
description: Erfahren Sie mehr über den Adobe Commerce-Standard-Support, den erweiterten Support und den Übergangszeitraum nur für Sicherheitslösungen mit Enddatum für die einzelnen Versionen.
exl-id: 9ee4ecc8-d893-412a-a605-5a8606a1b9a9
nudge: true
last-update: 2026-12-15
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
source-git-commit: d22c483644bb746412e7b05d2589dee4d48f2ce9
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 0%
---

# Adobe Commerce-Lebenszyklusrichtlinie

Um die Adobe Commerce-Lebenszyklusrichtlinie zu optimieren und die geschäftskritischen Anforderungen von Kunden zu unterstützen, bietet Adobe für jede Version ein dreijähriges Standard-Support-Fenster ab dem Datum der allgemeinen Verfügbarkeit und veröffentlicht in diesem Zeitraum Qualitätskorrekturen. Daten und Details zum Ende der Softwareunterstützung für jede Version finden Sie in der Tabelle [Ende der Supportdaten](#end-of-support-dates).

Adobe bietet keine Sicherheits- und Qualitätskorrekturen für Services und Software-Abhängigkeiten von Drittanbietern (wie PHP und MySQL), die das Ende des Lebenszyklus erreichen können, während sich Kunden in der dreijährigen oder verlängerten Support-Periode für Adobe Commerce befinden. Eine vollständige Liste der getesteten und unterstützten Technologien von Drittanbietern finden Sie in den [Systemanforderungen](../installation/system-requirements.md).

## Standard-Support

Der standardmäßige dreijährige Support-Zeitraum ab dem Datum der allgemeinen Verfügbarkeit. Der Standard-Support umfasst Qualitätskorrekturen, Sicherheits-Patches und vollständigen Adobe Commerce-Support auf Abruf.

- **Fehlerbehebungen für die Qualität** - Kunden können auf Fehlerbehebungen für die Qualität zugreifen, indem sie sich an den [Adobe Commerce-Support](https://experienceleague.adobe.com/de/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) wenden oder sich an den Self-Service [[!DNL Quality Patches Tool]](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) wenden.

- **Sicherheitskorrekturen** - Adobe bietet Sicherheitskorrekturen durch kumulative [Sicherheits-Patches](versioning-policy.md#security-patch-release) für den dreijährigen Support-Zeitraum. Für kritische Schwachstellen mit einem hohen Common Vulnerability Scoring System (CVSS)-Wert veröffentlicht Adobe optional auch [isolierte kritische Sicherheitskorrekturen](versioning-policy.md#isolated-critical-security-fix).

- **Hotfixes** - Für kritische Sicherheitsprobleme, z. B. Zero-Day-Sicherheitslücken, stellt Adobe [Hotfixes](https://support.magento.com/hc/en-us/sections/360003869892-Known-issues-patches-attached-) für alle Kunden mit einer unterstützten Version bereit, auch wenn sie nicht über den neuesten Patch oder die neueste Sicherheits-Patch-Version verfügen. Beachten Sie, dass ein Hotfix nicht vollständig ist und nicht alle Sicherheitsprobleme behebt, die durch eine Aktualisierung auf die neueste Version behoben würden.

## Erweiterte Unterstützung

- Adobe empfiehlt Kunden, so bald wie möglich ein Upgrade durchzuführen. Um jedoch eine größere Flexibilität bei der Anpassung an Upgrade-Pläne und Geschäftsanforderungen zu bieten, bietet Adobe ein Jahr zusätzlichen Support ohne zusätzliche Kosten für Adobe Commerce-Kunden unter den Versionen 2.4.6 und 2.4.7. Die Support-Erweiterung umfasst Qualitäts- und Sicherheits-Patches für die Kernanwendung. Adobe bietet in diesem Zeitraum keine Sicherheits- und Qualitätskorrekturen für Services und Softwareabhängigkeiten von Drittanbietern an. Die erweiterte Unterstützung für die Versionen Adobe Commerce 2.4.4 und 2.4.5 endet wie geplant im April und August 2026.

>[!NOTE]
>
>Adobe führt eine Richtlinie zur erzwungenen Versionsaktualisierung für Adobe Commerce on Cloud ein, um allen Kunden zu helfen, auf einer sicheren, unterstützten Plattform zu bleiben. Ab dem **1. Juni 2027** verwaltet Adobe keine Cloud-Umgebungen mehr, in denen nicht unterstützte Commerce-Versionen ausgeführt werden, und ist gezwungen, geeignete Maßnahmen zu ergreifen, um die Sicherheit der Adobe Commerce-Plattform und ihrer Kunden zu gewährleisten. Dazu gehört auch die Einstellung des Traffics auf die betroffene Infrastruktur. Infolgedessen wird Ihre E-Commerce-Storefront offline gehen. Wenn Sie in der Cloud ausführen, müssen Sie zu einer unterstützten Adobe Commerce-Version wechseln oder vor dem [Ende der erweiterten Unterstützung](lifecycle-policy.md#end-of-support-dates) für Ihre Veröffentlichungszeile zu [!DNL Adobe Commerce as a Cloud Service] migrieren. Wenn Sie Version 2.4.4 bis 2.4.9 verwenden, finden Sie in den [Sicherheits- und Compliance-Hinweisen](security-enforcement-policy.md) die spezifischen Aktionen und Fristen, die für Ihre Umgebung gelten.

## Übergangszeitraum nur für Sicherheitsleistungen

Ein einmaliger, zeitlich begrenzter Übergangszeitraum steht nur für die Versionen 2.4.4, 2.4.5 zur Verfügung, deren verlängerte Unterstützung 2025 oder 2026 endete, und 2.4.6, deren verlängerte Unterstützung am 31. August 2027 endet. Die Übergangszeit, in der nur die Sicherheit wichtig ist, bietet nur begrenzte isolierte Sicherheitskorrekturen (keine Qualitätskorrekturen) für 2.4.4 und 2.4.5 und nur für die Sicherheit relevante -p-Patches für 2.4.6.

Für Adobe Commerce 2.4.6 läuft dieser Zeitraum vom 1. September 2027 bis zum 31. Mai 2028. Adobe veröffentlicht weiterhin rein sicherheitsbezogene `-p` Patches, z. B. `2.4.6-p24`, `2.4.6-p25` und `2.4.6-p26`, ohne neue Qualitätskorrekturen. Der Adobe Commerce-Support bietet keine Fehlerbehebungen für funktionale Fehler, die während dieses Zeitraums eskaliert wurden.
In diesem Zeitraum:

- Adobe veröffentlicht isolierte Sicherheits-Patches für 2.4.4 und 2.4.5 und reine Sicherheits-Patches `-p` für 2.4.6.
- Adobe bietet keine Qualitätskorrekturen, [!DNL Quality Patches Tool] Patches oder technische Unterstützung über den Adobe Commerce-Support.
- Adobe bietet in diesem Zeitraum keine Sicherheitskorrekturen für Services und Softwareabhängigkeiten von Drittanbietern an.
- PCI-Compliance ist nicht garantiert. Siehe Ende der Lebensdauer von [PHP und PCI-Compliance](#php-end-of-life-and-pci-compliance).
- Isolierte Sicherheits-Patches sind nur für Adobe Commerce-Kunden verfügbar, nicht für Magento Open Source.

>[!IMPORTANT]
>
>Die Übergangszeit, die ausschließlich für die Sicherheit gilt, ist eine einmalige Ausnahme. Sie wird nicht über die veröffentlichten Daten hinaus verlängert. Behandeln Sie den Zeitraum „Nur Sicherheit“ als Migrationszeit, nicht als langfristige Support-Stufe. Wenden Sie sich an Ihr Konto-Team, wenn Sie Hilfe bei der Erstellung eines Migrationsplans benötigen.

## Ende der Support-Termine

Die folgende Tabelle zeigt den vollständigen Lebenszyklus für jede Adobe Commerce-Version, einschließlich der Erzwingungstermine für die Aktualisierung der neuen Version für Adobe Commerce in Cloud-Umgebungen.

{{$include /help/_includes/templated/release/end-of-support-dates.md}}

## Support-Zeitleiste

Die Support-Zeitleiste ordnet für jede Adobe Commerce-Release-Reihe die Support-Zeiträume vierteljährlich zu. Verwenden Sie die zuvor in diesem Thema bereitgestellten Tabellen für genaue Enddaten.

Für Adobe Commerce 2.4.6 umfasst das 3. Quartal 2027 eine verlängerte Unterstützung bis zum 31. August und den Beginn des Übergangszeitraums, der nur für die Sicherheit gilt, am 1. September. Reine Sicherheits-Patches für `-p` werden bis zum 31. Mai 2028 ohne neue Qualitätskorrekturen fortgesetzt.

<table style="table-layout:auto">
<thead>
  <tr>
    <th colspan="1"></th>
    <th colspan="4">2022</th>
    <th colspan="4">2023</th>
    <th colspan="4">2024</th>
    <th colspan="4">2025</th>
    <th colspan="4">2026</th>
    <th colspan="4">2027</th>
    <th colspan="4">2028</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Commerce</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
  </tr>
  <tr>
    <td>2.4.4</td>
    <td></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="5" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.5</td>
    <td colspan="2"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="4" style="background-color:#FFBF00"></td>
    <td colspan="9"></td>
  </tr>
  <tr>
    <td>2.4.6</td>
    <td colspan="4"></td>
    <td colspan="15" style="background-color:#67ac68;"></td>
    <td colspan="3" style="background-color:#ffd700;"></td>
    <td style="background-color:#ffd700;">Support bis zum 31. August verlängert; nur Sicherheit ab 1. September</td>
    <td colspan="3" style="background-color:#FFBF00;">Nur-Sicherheits-Patches bis zum 31. Mai 2028; keine neuen Qualitätskorrekturen</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.7</td>
    <td colspan="9"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.8</td>
    <td colspan="13"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2"></td>
  </tr>
</tbody>
</table>

**Schlüssel**

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td style="background-color:#67ac68;"></td>
   <td>Standard-Support</td>
  </tr>
  <tr>
   <td style="background-color:#ffd700;"></td>
   <td>Erweiterte Unterstützung</td>
  </tr>
    <tr>
   <td style="background-color:#FFBF00;"> </td>
   <td>Erweiterte Sicherheitskorrekturen</td>
  </tr>
 </tbody>
</table>

## Platform-Abhängigkeiten

Um auf einer unterstützten Commerce-Version zu bleiben, sind auch unterstützte Plattformabhängigkeiten erforderlich. Adobe bietet keine Sicherheits- und Qualitätskorrekturen für Services und Software-Abhängigkeiten von Drittanbietern - wie MariaDB, OpenSearch, Redis, Valkey, RabbitMQ und andere -, die möglicherweise das Ende des Lebenszyklus erreichen, während Sie die dreijährige oder verlängerte Support-Periode für Adobe Commerce durchlaufen. Detaillierte Informationen finden Sie unter [Sicherheits- und Betriebsmodell mit gemeinsamer Verantwortung](../security-and-compliance/shared-responsibility.md).

Sie sind für die Pflege aller Drittanbieterabhängigkeiten und Plattformdienste für Versionen verantwortlich, die aktiv unterstützt werden. Die vollständige Liste der getesteten und unterstützten Technologien von Drittanbietern finden Sie unter [Systemanforderungen](../installation/system-requirements.md).

>[!IMPORTANT]
>
>Das Ausführen nicht unterstützter Abhängigkeitsversionen kann zu einer Sicherheitslücke in Ihrer Cloud-Instanz führen, die Adobe nicht beheben kann. In solchen Fällen ist Adobe gezwungen, geeignete Maßnahmen zu ergreifen, um die Sicherheit der Adobe Commerce-Plattform und ihrer Kunden zu gewährleisten. Dazu gehört auch die Einstellung des Traffics auf die betroffene Infrastruktur. Infolgedessen wird Ihre E-Commerce-Storefront offline gehen.
>
>Wenn eine Umgebung nach der Traffic-Aussetzung weiterhin nicht konform ist, kann Adobe Cloud-Services beenden und den Stilllegungsprozess starten. Als Ergebnis der Stilllegung werden alle Daten und Assets in der gehosteten E-Commerce-Umgebung, einschließlich aller Instanzen, Umgebungen und Zweige, dauerhaft gelöscht und können nicht wiederhergestellt werden. In den [Erforderlichen Aktionen und Fristen zur Sicherung von Commerce-Umgebungen](security-enforcement-policy.md) finden Sie Informationen zum Zeitplan für diese Upgrades und zu dem Support, der Ihnen während des gesamten Prozesses zur Verfügung steht.

## PHP End of Life und PCI-Compliance

Sie sind dafür verantwortlich, den Support-Status der in Ihren Umgebungen verwendeten PHP-Versionen zu überwachen.

Die folgenden PHP-Versionen, die von älteren Commerce-Versionen verwendet werden, haben das Ende des Lebenszyklus erreicht oder werden es erreichen, was direkte Auswirkungen auf die PCI-Compliance hat.

| PHP-Version | Ende der Nutzungsdauer | Betroffene Commerce-Versionen | Auswirkungen auf die PCI-Compliance |
| ------------- | ------------------ | ---------------------------- | ------------------------ |
| PHP 8.1 | &#x200B;31. Dezember 2025 | 2.4.4, 2.4.5 und 2.4.6 (wenn PHP 8.1 verwendet wird) | PCI-Compliance in Gefahr — Die Ausführung von PHP 8.1 nach dem Ende des Lebenszyklus bedeutet, dass Sicherheitslücken in PHP möglicherweise keine Fehlerbehebungen erhalten, was die PCI-Compliance gefährdet. Bewertung des Compliance-Status und Priorisierung von Upgrades |
| PHP 8.2 | &#x200B;31. Dezember 2026 | 2.4.6 (wenn PHP 8.2 verwendet wird) | PCI-Compliance ab Ende 2026 gefährdet — Planen Sie ein Upgrade oder eine Migration vor Ende 2026, um die PCI-Compliance aufrechtzuerhalten. |

{style="table-layout:auto"}

>[!IMPORTANT]
>
>**Hinweis zur PCI-Compliance:** Die Bewertung der PCI-Compliance liegt in der Verantwortung des Händlers. Adobe empfiehlt den Händlern dringend, sich mit ihrem qualifizierten Sicherheitsexperten in Verbindung zu setzen und so bald wie möglich den Umstieg auf eine unterstützte Commerce-Version und eine unterstützte PHP-Version zu priorisieren. Informationen zu den Zeitplänen für die PHP-Unterstützung finden Sie unter [Von PHP unterstützte Versionen](https://www.php.net/supported-versions.php) und [PHP-Ende](https://www.php.net/eol.php).

## Upgrade- und Migrationsoptionen

Wenn Sie eine Version verwenden, die das Ende des Support-Zeitraums naht oder überschritten hat, ergreifen Sie jetzt die erforderlichen Maßnahmen. Wenn Sie auf einer nicht unterstützten Version bleiben, riskieren Sie für Ihren Store Sicherheitslücken, Compliance-Probleme und den Verlust von Support. Adobe bietet die folgenden Pfade zum Wechsel zu einer unterstützten Version.

### Empfohlener Pfad: Migrieren zu Adobe Commerce as a Cloud Service

[!DNL Adobe Commerce as a Cloud Service] ist die gehostete Commerce-Plattform der nächsten Generation von Adobe und Adobes empfohlenes langfristiges Ziel für alle Kunden von Adobe Commerce on Cloud.

- Adobe verwaltet alle Infrastrukturen, Patches und Upgrades automatisch.
- Sie sind immer auf unterstützter, konformer Infrastruktur - die Situation nach dem Ende der Nutzungsdauer tritt nicht wieder auf.
- Sie erhalten Zugriff auf die neuesten Funktionen von Adobe: KI-gestütztes Merchandising, zusammensetzbare Storefront-Architektur und native Adobe Experience Cloud-Integrationen.
- Sie können wiederkehrende Upgrade-Zyklen vermeiden.

Wenden Sie sich an Ihr Adobe-Account-Team, um eine Migrationsbewertung durchzuführen. Siehe [Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/de/docs/commerce/cloud-service/overview) für eine Produktübersicht.

### Alternativpfad: Upgrade auf eine unterstützte Adobe Commerce-On-Cloud- oder -On-Premise-Version

Wenn Sie nicht sofort nach [!DNL Adobe Commerce as a Cloud Service] migrieren können, können Sie ein Upgrade auf die neueste unterstützte Version von Adobe Commerce on Cloud durchführen. Dadurch gelangen Sie zu einem vollständig unterstützten, modernen Infrastrukturstapel, während Ihr vorhandenes Commerce on Cloud-Bereitstellungsmodell beibehalten wird.

Beachten Sie, dass durch diesen Pfad zukünftige Upgrade-Verpflichtungen nicht entfallen. Kunden mit Adobe Commerce in Cloud-Bereitstellungen müssen mit dem Upgrade fortfahren, wenn die Versionszeilen das Datum der Versionsaktualisierung erreichen.

<!-- Last updated from includes: 2026-09-17 14:58:18 -->
