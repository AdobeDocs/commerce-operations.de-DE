---
title: 'ACSD-54418: Fester Rabattbetrag, der fälschlicherweise dem untergeordneten Produkt des dynamisch Preispakets hinzugefügt wurde'
description: Wenden Sie den Patch ACSD-54418 an, um das Adobe Commerce-Problem zu beheben, bei dem der feste Rabattbetrag fälschlicherweise auf jedes untergeordnete Produkt des dynamisch berechneten Bundles angewendet wird.
feature: Shopping Cart
role: Admin, Developer
exl-id: f7b57361-9056-4eec-a393-dadb65aa595b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '344'
ht-degree: 0%
---
# ACSD-54418: Fester Rabattbetrag, der fälschlicherweise zum untergeordneten Produkt des dynamisch preispflichtigen Pakets hinzugefügt wurde.

Mit dem Patch ACSD-54418 wird das Problem behoben, dass der feste Rabattbetrag fälschlicherweise auf jedes untergeordnete Produkt des dynamisch preispflichtigen Pakets angewendet wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.42 installiert ist. Die Patch-ID ist ACSD-54418. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der feste Rabattbetrag wird fälschlicherweise auf jedes untergeordnete Produkt des Pakets mit dynamischem Preis angewendet.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine **[!UICONTROL bundle product]** mit dynamischen Preisen und *2* Bundle-Optionen.
1. Erstellen Sie eine **[!UICONTROL cart price rule]** mit einem bestimmten Gutscheincode, der nur für das gebündelte Produkt **[!UICONTROL SKU]** gilt und einen festen Rabatt hat.
1. Fügen Sie das gebündelte Produkt zum Warenkorb hinzu.
1. **[!UICONTROL coupon code]** anwenden.
1. Überprüfen Sie den auf den Warenkorb angewendeten Rabatt.

<u>Erwartete Ergebnisse</u>:

Der Rabatt wird nur einmal auf das gesamte gebündelte Produkt angewendet.

<u>Tatsächliche Ergebnisse</u>:

Der Rabatt wird auf jedes untergeordnete Bundle-Produkt angewendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
