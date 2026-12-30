---
title: 'ACSD-66302: Artikel auf der Wunschliste, die nach Store-ID statt nach Website gefiltert wurden'
description: Wenden Sie den Patch ACSD-66302 an, um das Adobe Commerce-Problem zu beheben, bei dem Wunschlistenelemente in [!DNL GraphQL]-Anfragen nach Store-ID statt nach Website gefiltert werden.
feature: GraphQL
role: Admin, Developer
type: Troubleshooting
exl-id: c1a9eadc-0321-4f5c-ba82-533286a1f24f
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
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
source-wordcount: '336'
ht-degree: 0%
---
# ACSD-66302: Artikel auf der Wunschliste, die nach Store-ID statt nach Website gefiltert wurden

Der Patch ACSD-66302 behebt das Problem, dass in [!DNL GraphQL]-Anfragen Wunschlistenelemente nach Store-ID statt nach Website gefiltert werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID ist ACSD-66302. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Wunschlistenelemente werden fälschlicherweise nach Store-ID statt nach Website gefiltert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt.
1. Erstellen Sie eine zusätzliche Storeview.
1. Wechseln Sie in Admin zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Wish List]** > **[!UICONTROL General Options]** und setzen Sie **[!UICONTROL Enable Multiple Wish Lists]** auf `Yes`.
1. Gehen Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Web]** > **[!UICONTROL Url Options]** und setzen Sie **[!UICONTROL Add Store Code to Urls]** auf `Yes`.
1. Kundenkonto erstellen.
1. Verwenden Sie eine [!DNL GraphQL]-Anfrage, um das Kunden-Authentifizierungs-Token abzurufen.
1. Melden Sie sich als Kunde an.
1. Select die **[!UICONTROL Default Store View]** und fügen Sie das Produkt zur Wunschliste hinzu.
1. Store-Ansicht zu *Test* wechseln.
1. Bestätigen Sie, dass das Produkt weiterhin auf der Wunschliste angezeigt wird (korrektes Verhalten).
1. Die folgende [!DNL GraphQL]-Abfrage ausführen:

   ```text
   {
     customer {
       wishlists {
         id
         name
         items_count
         items_v2 {
           items {
             id
             product {
               uid
               name
               sku
             }
           }
         }
       }
     }
   }
   ```

1. Führen Sie die Abfrage im Standardspeicher durch. Das Produkt wird erwartungsgemäß angezeigt.
1. Führen Sie dieselbe Abfrage im Testspeicher aus. Das Produkt wird nicht angezeigt.

<u>Erwartete Ergebnisse</u>:

Das Produkt sollte über [!DNL GraphQL] Abfragen in allen Store-Ansichten innerhalb derselben Website sichtbar sein.

<u>Tatsächliche Ergebnisse</u>:

Produkt verschwindet von der Wunschliste, wenn die Store-Ansichten gewechselt werden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
