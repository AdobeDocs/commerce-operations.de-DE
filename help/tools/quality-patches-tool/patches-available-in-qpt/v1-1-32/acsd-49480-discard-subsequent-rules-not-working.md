---
title: 'ACSD-49480: Nachfolgende Regeln verwerfen funktioniert nicht'
description: Wenden Sie den Patch „ACSD-49480“ an, um das Adobe Commerce-Problem zu beheben, bei dem [!UICONTROL Cart Price Rule - Discard Subsequent Rules] nicht wie beabsichtigt funktioniert.
feature: Price Rules
role: Admin
exl-id: 1919043b-99a8-46a2-94df-9285c05bec7b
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '355'
ht-degree: 0%
---
# ACSD-49480: [!UICONTROL Cart Price Rule - Discard Subsequent Rules] funktioniert nicht wie beabsichtigt

Der Patch „ACSD-49480“ behebt das Problem, dass [!UICONTROL Cart Price Rule - Discard Subsequent Rules] nicht wie beabsichtigt funktioniert. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.32 installiert ist. Die Patch-ID ist ACSD-49480. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!UICONTROL Cart Price Rule - Discard Subsequent Rules] funktioniert nicht wie beabsichtigt.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine **[!UICONTROL Cart Price Rule]** mit einem Couponcode (nennen Sie ihn *TEST*), der dem *Produkt-ID 1* auf der Registerkarte **[!UICONTROL Actions]** einen Rabatt von 10 USD gewährt, wobei [!UICONTROL Discard Subsequent Rules] auf *[!UICONTROL Yes]* und [!UICONTROL Priority] auf *1* gesetzt ist.
1. Erstellen Sie eine weitere **[!UICONTROL Cart Price Rule]** ohne Couponcode, der *Produkt-ID 2* einen Rabatt von 5 $ auf die Registerkarte **[!UICONTROL Actions]** gewährt, wobei [!UICONTROL Priority] auf *2* gesetzt ist. Wir nehmen an, dass es sich um einen globalen Verkauf für *Produkt-ID 2* handelt.
1. Gehen Sie zur Frontend-Site und fügen Sie *Produkt-ID 1* und *Produkt-ID 2* in den Warenkorb ein.
1. Den Gutscheincode *TEST* anwenden.

<u>Erwartete Ergebnisse</u>

* *Rabatt 1* wird auf *Produkt-ID 1* angewendet.
* *Rabatt 2* wird auf *Produkt-ID 2* angewendet.

<u>Tatsächliche Ergebnisse</u>

* Nur *Rabatt 1* wird auf *Produkt-ID 1* angewendet.
* *Rabatt 2* wird nicht auf *Produkt-ID 2* angewendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
