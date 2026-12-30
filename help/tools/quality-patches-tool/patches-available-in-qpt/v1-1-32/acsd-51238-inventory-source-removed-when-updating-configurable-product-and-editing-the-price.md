---
title: 'ACSD-51238: Die Inventarquelle wird entfernt, wenn ein konfigurierbares Produkt aktualisiert und der Preis bearbeitet wird'
description: Wenden Sie den ACSD-51238 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die Inventarquelle entfernt wird, wenn ein konfigurierbares Produkt aktualisiert und der Preis bearbeitet wird.
feature: Configuration, Inventory, Orders, Products
role: Admin
exl-id: 785f012f-e064-4ac6-b559-9e9aa42c679c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '344'
ht-degree: 0%
---
# ACSD-51238: Die Inventarquelle wird entfernt, wenn ein konfigurierbares Produkt aktualisiert und der Preis bearbeitet wird

Mit dem Patch ACSD-51238 wird das Problem behoben, dass die Inventarquelle entfernt wird, wenn ein konfigurierbares Produkt aktualisiert und der Preis bearbeitet wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.32 installiert ist. Die Patch-ID ist ACSD-51238. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Bestandsquelle wird beim Aktualisieren eines konfigurierbaren Produkts und Bearbeiten des Preises entfernt.

<u>Schritte zur Reproduktion</u>:

1. **[!DNL Adobe Commerce]** mit **[!DNL Inventory module]** installieren
1. Wechseln Sie zu **[!UICONTROL Admin]** -> **[!UICONTROL Stores]** -> **[!UICONTROL Inventory]** und erstellen Sie *zwei Quellen* und *zwei Lager*.
1. **[!UICONTROL configurable product]** erstellen und **[!UICONTROL default sources]** oder **[!UICONTROL newly created sources]** zuweisen.
1. Klicken Sie auf **[!UICONTROL next button]** und *speichern* Sie das Produkt.
1. Bearbeiten Sie nun dieselbe **[!UICONTROL Configurable Product]** und klicken Sie in **[!UICONTROL Configuration tab]** auf **[!UICONTROL Edit Configuration]**.
1. Ändern Sie in `Step 3: Bulk Images,Price and Quantity` die `price` und verlassen Sie `Quantity` und `Images` in `Skip quantity at this time` bzw. `Skip image uploading at this time`.
1. Klicken Sie auf **[!UICONTROL next button]** und generieren Sie das Produkt.

<u>Erwartete Ergebnisse</u>

Die Menge pro Quelle innerhalb von **[!UICONTROL Configuration tab]** darf nicht leer sein.

<u>Tatsächliche Ergebnisse</u>

Die Menge pro Quelle innerhalb von **[!UICONTROL Configuration tab]** ist leer.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
