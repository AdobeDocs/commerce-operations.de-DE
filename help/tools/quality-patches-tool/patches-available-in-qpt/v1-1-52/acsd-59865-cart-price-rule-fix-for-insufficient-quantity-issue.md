---
title: 'ACSD-59865: [!UICONTROL Cart Price Rule] kann frühere Regeln aufgrund unzureichender Produktmenge nicht aufheben'
description: Wenden Sie den Patch ACSD-59865 an, um das Adobe Commerce-Problem zu beheben, bei dem der Wert „Rabattmengenschritt“ in „Fester Betragsrabatt“, „Prozentsatz des Produktpreisrabatts“ und „X kaufen“ und „Y erhalten“ [!UICONTROL Cart Price Rules] den Vorgang der vorherigen Regeln nicht mehr abbrechen.
feature: Price Rules
role: Admin, Developer
exl-id: 5838a740-018d-44c2-8135-54426ea08627
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '449'
ht-degree: 0%
---
# ACSD-59865: [!UICONTROL Cart Price Rule] kann frühere Regeln aufgrund unzureichender Produktmenge nicht aufheben

Mit dem Patch „ACSD-59865“ wird das Problem behoben, dass der Wert *[!UICONTROL Discount quantity step]* in *[!UICONTROL Fixed amount discount],* *[!UICONTROL Percent of product price discount],* und *[!UICONTROL Buy X get Y]* [!UICONTROL Cart Price Rules] die Aktion der vorherigen Regeln nicht mehr abbricht. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.52 installiert ist. Die Patch-ID ist ACSD-59865. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!UICONTROL Cart Price Rule] kann zuvor angewendete Regeln aufgrund einer unzureichenden Produktmenge im Warenkorb nicht löschen.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Administrator an.
1. Gehen Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL Cart Price Rules]** und klicken Sie auf **[!UICONTROL Add New rule]**.
   * Satz **[!UICONTROL Rule Name]** = *Test - 1*
   * Select alle *Websites* und *Kundengruppen*
   * Satz **[!UICONTROL Priority]** = *0*
   * Zum Abschnitt **[!UICONTROL Actions]** wechseln:
     * **[!UICONTROL Apply]** = *Prozentsatz des Produktpreisrabatts* festlegen
     * Satz **[!UICONTROL Discount amount]** = *10*
     * Satz **[!UICONTROL Maximum Qty Discount is Applied To]** = *100*
     * Satz **[!UICONTROL Discount Qty Step (Buy X)]** = *0*
     * **[!UICONTROL Discard subsequent rules]** auf *Nein* festlegen
1. Löschen Sie den Cache.
1. Gehen Sie zur Storefront, fügen Sie einen Artikel zum Warenkorb hinzu und fahren Sie mit *Checkout/Warenkorb* fort.
1. Überprüfen Sie, ob der Rabatt von *10%* auf Ihren Warenkorb angewendet wird.
1. Kehren Sie zu **[!UICONTROL Cart Price Rules]** zurück und erstellen Sie eine neue Regel.
   * Satz **[!UICONTROL Rule Name]** = *Test - 2*
   * Select alle **[!UICONTROL Websites]** und **[!UICONTROL Customer Groups]**
   * Satz **[!UICONTROL Priority]** = *2*
   * Navigieren Sie zum Abschnitt **[!UICONTROL Actions]**:
     * **[!UICONTROL Apply]** = *Prozentsatz des Produktpreisrabatts* festlegen
     * Satz **[!UICONTROL Discount amount]** = *20*
     * Satz **[!UICONTROL Maximum Qty Discount is Applied To]** = *100*
     * Satz **[!UICONTROL Discount Qty Step (Buy X)]** = *3*
1. Löschen Sie den Cache.
1. Geh wieder zurück in die Storefront.
1. Aktualisieren Sie den Warenkorb, um die Regeln zu aktualisieren. Vergewissern Sie sich, dass der Rabatt von *10%* nicht mehr angewendet wird.
1. Fügen Sie Artikel zu Ihrem Warenkorb hinzu, bis die Menge den für die zweite Regel erforderlichen Wert für *Schritt* erreicht.

<u>Erwartete Ergebnisse</u>:

Die erste [!UICONTROL Cart Price Rule] wird angewendet, wenn die Bedingungen der zweiten Regel erfüllt sind.

<u>Tatsächliche Ergebnisse</u>:

Die Preisregeln werden wie im Admin-Dashboard konfiguriert angewendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
