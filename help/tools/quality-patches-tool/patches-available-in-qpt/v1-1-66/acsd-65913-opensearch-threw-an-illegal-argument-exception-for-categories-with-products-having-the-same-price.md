---
title: 'ACSD-65913: [!DNL OpenSearch] gibt eine Illegal_Argument_Exception für Kategorien aus, für die Produkte denselben Preis haben'
description: Wenden Sie den Patch ACSD-65913 an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL Opensearch] eine Illegal_Argument_Exception (“[from]-Parameter darf nicht negativ sein„) in den Kategorien auslöst, die alle Produkte mit demselben Preis enthalten.
feature: Search
role: Admin, Developer
type: Troubleshooting
exl-id: 984db32e-1a0d-4e0a-a83b-7fe909226ed3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '384'
ht-degree: 0%
---
# ACSD-65913: [!DNL OpenSearch] gibt eine `illegal_argument_exception` für Kategorien aus, für die Produkte denselben Preis haben

Mit dem Patch „ACSD-65913“ wird das Problem behoben, dass [!DNL OpenSearch] für Kategorien mit Produkten, die denselben Preis haben, eine `illegal_argument_exception` ausgelöst hat. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 installiert ist. Die Patch-ID ist ACSD-65913. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL OpenSearch] gibt beim Laden von Kategorien, in denen alle Produkte denselben Preis hatten, einen `illegal_argument_exception` (*[From]-Parameter darf nicht negativ sein*) aus.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie [!DNL OpenSearch] Version 2.19.1 und legen Sie sie als Standard-Suchmaschine fest.
1. Konfigurieren Sie das Produktattribut **[!UICONTROL Price]**, damit es in der mehrschichtigen Navigation sichtbar ist:
   1. **[!UICONTROL Visible in Advanced Search]**: *Ja*
   1. **[!UICONTROL Comparable on Storefront]**: *Ja*
   1. **[!UICONTROL Use in Layered Navigation]**: *Filterbar (mit Ergebnissen)*
1. Wechseln Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Catalog]** > **[!UICONTROL Layered Navigation]**. **[!UICONTROL Price Navigation Step Calculation]** auf *Automatisch festlegen (Produktzahl angleichen)*.
1. Erstellen Sie eine Kategorie mit sechs Produkten, die alle den gleichen Preis haben:
   1. Artikelnummer: product_super_0-1-1-1, Preis: $150
   1. Artikelnummer: product_super_0-1-1, Preis: $48
   1. Artikelnummer: product_super_0-1, Preis: $48
   1. Artikelnummer: product_super_0, Preis: $48
   1. Artikelnummer: product_super_0-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1, Preis: $48
   1. Artikelnummer: product_super_0-1-1-1-1-1-1-1-1-1-1-1-1-1, Preis: $48
1. Führen Sie den folgenden Befehl aus:
   `bin/magento indexer:reindex`
1. Öffnen Sie die Kategorieseite. Es wird ein Fehler angezeigt:
   *[From]-Parameter darf nicht negativ sein, gefunden [-1]*

<u>Erwartete Ergebnisse</u>:

[!DNL OpenSearch] sollte keine `illegal_argument_exception` auslösen, wenn alle Produkte in einer Kategorie denselben Preis haben.

<u>Tatsächliche Ergebnisse</u>:

* [!DNL OpenSearch] gibt eine `illegal_argument_exception` mit der Nachricht aus:
  *[From]-Parameter darf nicht negativ sein, gefunden [-1]*

* Die Datei `var/log/exception.log` enthält:

  ```text
  [2025-05-14T22:39:33.595272+00:00] report.CRITICAL: [!DNL OpenSearch]\Common\Exceptions\BadRequest400Exception: {"error":{"root_cause":[{"type":"illegal_argument_exception","reason":"[from] parameter cannot be negative, found [-1]"}],"type":"illegal_argument_exception","reason":"[from] parameter cannot be negative, found [-1]"},"status":400}
  ```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
