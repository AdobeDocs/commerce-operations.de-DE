---
title: '[!DNL ACSD-47280]: Durch Deaktivieren des freigegebenen Katalogs erhalten Sie falsche Produktsuchergebnisse'
description: Wenden Sie den Patch [!DNL ACSD-47280] an, um zu beheben, dass die richtigen Suchergebnisse angezeigt werden, wenn die Funktion „Freigegebener Katalog“ deaktiviert ist.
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
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '305'
ht-degree: 0%
---
# [!DNL ACSD-47280]: Durch Deaktivieren des freigegebenen Katalogs erhalten Sie falsche Produktsuchergebnisse

Der Patch [!DNL ACSD-47280] behebt die Anzeige der richtigen Suchergebnisse, wenn die Funktion [!DNL shared catalog] deaktiviert ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.22 installiert ist. [!DNL patch ID] ist [!DNL ACSD-47280]. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Durch Deaktivieren von [!DNL shared catalog] erhalten Sie falsche Produktsuchergebnisse.

<u>Voraussetzungen</u>:

* [!DNL B2B] Module installiert

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine zweite Website.
1. Weisen Sie der zweiten Website ein Produkt zu.
1. Produkte auf der **zweiten Website** mit [!DNL GraphQL] überprüfen:

   ```GraphQL
   {
     products(search: "bag", pageSize: 2) {
       total_count
       items {
         name
         sku
       }
       page_info {
         page_size
         current_page
       }
     }
   }
   ```

1. Aktivieren Sie **[!UICONTROL Shared Catalog]** auf Standard [!DNL scope].
1. Die [!DNL GraphQL]-Anfrage zeigt für die zweite Website keine Produkte mehr an, was das richtige Ergebnis ist.
1. Zur [!DNL scope] der zweiten Website gehen und **[!UICONTROL Company]** deaktivieren.

<u>Erwartete Ergebnisse</u>:

Die [!DNL GraphQL]-Anfrage sollte weiterhin Produkte für die zweite Website enthalten.

<u>Tatsächliche Ergebnisse</u>:

Die [!DNL GraphQL]-Anfrage zeigt keine Produkte für die zweite Website an.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
