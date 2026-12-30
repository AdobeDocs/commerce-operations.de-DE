---
title: 'ACSD-64813: Die Zuweisung von Kategorien im freigegebenen Katalog [!DNL B2B] über die REST-API wird langsam aufgehoben'
description: Wenden Sie den Patch ACSD-64813 an, um das Adobe Commerce-Problem zu beheben, bei dem das Aufheben der Zuweisung von Kategorien in einem [!DNL B2B] freigegebenen Katalog über die REST-API langsam ist.
feature: B2B, REST, Categories
role: Admin, Developer
type: Troubleshooting
exl-id: e6fd89c2-d3c0-462f-b328-7a80b456d96d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '339'
ht-degree: 0%
---
# ACSD-64813: Die Zuweisung von Kategorien im freigegebenen Katalog [!DNL B2B] über die REST-API wird langsam aufgehoben

Mit dem Patch „ACSD-64813“ wird das Problem behoben, dass die Zuweisung von Kategorien in einem [!DNL B2B] freigegebenen Katalog über die REST-API langsam aufgehoben wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 installiert ist. Die Patch-ID ist ACSD-64813. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Zuweisung von Kategorien in einem [!DNL B2B] freigegebenen Katalog über die REST-API wird langsam aufgehoben.

<u>Schritte zur Reproduktion</u>:

1. **[!UICONTROL B2B]**, **[!UICONTROL Company]** und **[!UICONTROL Shared Catalog]** aktivieren.
1. Generieren Sie 30.000 aktive, vorrätige Produkte.
1. Erstellen Sie einen [benutzerdefinierten freigegebenen Katalog](https://experienceleague.adobe.com/en/docs/commerce-admin/b2b/shared-catalogs/catalog-shared#actions-controls) und weisen Sie ihm alle Produkte zu.
1. Erstellen Sie eine neue Kategorie unter der standardmäßigen Stammkategorie und weisen Sie ihr einige Produkte zu.
1. Verwenden Sie das Admin-Token, um den REST-API-Endpunkt `rest/all/V1/sharedCatalog/<shared_catalog_id>/assignCategories` mit der neuen Kategorie-ID aufzurufen.

   ```json
   {
     "categories": [
       { "id": <new category id> }
     ]
   }
   ```

1. Bestätigen Sie, dass die Antwort *true* lautet.
1. `bin/magento cron:run` zweimal ausführen oder Neuindizierung durchführen.
1. Verwenden Sie das Admin-Token, um den REST-API-Endpunkt `rest/all/V1/sharedCatalog/<shared_catalog_id>/unassignCategories` mit der neuen Kategorie-ID aufzurufen.

   ```json
   {
     "categories": [
       { "id": <new category id> }
     ]
   }
   ```

<u>Erwartete Ergebnisse</u>:

Der Vorgang sollte in angemessener Zeit (unter einigen Minuten) abgeschlossen sein.

<u>Tatsächliche Ergebnisse</u>:

Die Ausführung dauert etwa 30 Minuten oder führt zu einem Zeitüberschreitungsfehler.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
