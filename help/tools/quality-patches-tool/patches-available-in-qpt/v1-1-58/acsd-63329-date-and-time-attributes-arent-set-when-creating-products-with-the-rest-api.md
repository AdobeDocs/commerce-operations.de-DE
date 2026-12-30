---
title: 'ACSD-63329: Datums- und Uhrzeitattribute werden beim Erstellen von Produkten mit der REST-API nicht festgelegt'
description: Wenden Sie den ACSD-63329-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem beim Erstellen von Produkten mit der REST-API keine Standardwerte für die Datums- und Uhrzeitfelder festgelegt sind.
feature: REST
Role: Admin, Developers
exl-id: d8e7917b-07a5-465b-944b-fd6168dea63c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-wordcount: '334'
ht-degree: 0%
---
# ACSD-63329: Beim Erstellen von Produkten mit der REST-API werden keine Standardwerte für Datums- und Uhrzeitfelder festgelegt

Mit dem Patch „ACSD-63329“ wird das Problem behoben, dass beim Erstellen eines neuen Produkts mit der REST-API keine Standardwerte für die Datums- und Uhrzeitfelder festgelegt wurden: `/rest/default/V1/products`. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-63329. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Erstellen von Produkten mit der REST-API werden keine Standardwerte für die Felder „Datum“ und „Uhrzeit“ festgelegt: `/rest/default/V1/products`

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein **[!UICONTROL Product]**-Attribut, legen Sie seinen Standardwert auf `12/31/2020` fest und legen Sie **[!UICONTROL Catalog Input Type for Store Owner]** auf ***[!UICONTROL Date]*** oder ***[!UICONTROL Date and Time]***.
1. Erstellen Sie ein weiteres Attribut vom Typ Text und setzen Sie den Standardwert auf ***Testwert***.
1. Erstellen Sie ein neues Produkt mithilfe einer REST-API-POST-Anfrage an `/rest/all/V1/products/`.

   ```json
       {
           "product": {
               "sku": "testsku2",
               "name": "Test Api Product 2",
               "attribute_set_id": 4,
               "price": 100,
               "status": 1,
               "visibility": 4,
               "type_id": "simple",
               "weight": 20,
               "extension_attributes": {
                   "website_ids": [
                       1
                   ]
               }
           }
       }
   ```

1. Überprüfen Sie die für die oben genannten Attribute gespeicherten Werte.

<u>Erwartete Ergebnisse</u>:

Der Standardwert sollte beim Erstellen eines Produkts mithilfe der API in Attributen vom Typ **[!UICONTROL Date/Datetime]** gespeichert werden.

<u>Tatsächliche Ergebnisse</u>:

Der Standardwert wird für das Attribut **[!UICONTROL Text]** gespeichert, nicht jedoch für das Attribut **[!UICONTROL Date type]**. Der Wert für das Attribut **[!UICONTROL Date]** ist leer.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
