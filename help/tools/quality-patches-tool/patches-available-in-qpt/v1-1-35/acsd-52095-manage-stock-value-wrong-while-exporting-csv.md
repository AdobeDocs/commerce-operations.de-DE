---
title: 'ACSD-52095: Verwalten des Lagerwerts ist beim Exportieren von CSV falsch'
description: Wenden Sie den Patch ACSD-52095 an, um das Adobe Commerce-Problem zu beheben, bei dem der Lagerwert des Produkts „Verwalten“ beim Exportieren von CSV falsch ist.
feature: Inventory, Products
role: Admin, Developer
exl-id: 1f8415aa-23c6-480a-b54d-37b2b2d3199a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52095: [!UICONTROL Manage Stock]-Wert ist beim Exportieren von CSV falsch

Mit dem Patch „ACSD-52095“ wird das Problem behoben, dass der Wert für das Produkt `manage_stock` beim Exportieren von CSV falsch ist. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-52095. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.5-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Wert `manage_stock` wird in der CSV-Datei nach dem Produktexport fälschlicherweise auf 0 gesetzt.

<u>Schritte zur Reproduktion</u>:

1. Gehen Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]** und setzen Sie **[!UICONTROL Manage Stock]** = *[!UICONTROL No]*.
1. Ein neues Produkt erstellen und speichern.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Export]**.
1. Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products]* und exportieren Sie die Produkte.
1. Überprüfen Sie die generierte CSV-Datei: `manage_stock` = 0, `use_config_manage_stock` = 1.
1. Wechseln Sie erneut zu **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]** und legen Sie **[!UICONTROL Manage Stock]** = *[!UICONTROL Yes]* fest.
1. Navigieren Sie zu **System** > **Exportieren**.
Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products and export the products]*.
1. Überprüfen Sie die generierte CSV-Datei: `manage_stock` = 0, `use_config_manage_stock` = 1.
1. Öffnen Sie das Produkt im Admin-Bereich. Wechseln Sie zu **[!UICONTROL Advanced Inventory]** und überprüfen Sie den Wert für **[!UICONTROL Manage Stock]**.

<u>Erwartete Ergebnisse</u>

Der **[!UICONTROL Manage Stock]**-Wert ist *1*, wenn er für die Produkte aktiviert ist.

<u>Tatsächliche Ergebnisse</u>

Der **[!UICONTROL Manage Stock]**-Wert ist *0*, wenn er für die Produkte aktiviert ist.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
