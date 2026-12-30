---
title: 'ACSD-49042: Produkt mit unendlicher Rückbestellung kann nicht über die Storefront bestellt werden'
description: Wenden Sie den Patch ACSD-49042 an, um das Adobe Commerce-Problem zu beheben, bei dem ein Produkt mit unendlicher Rückreihenfolge nicht über die Storefront bestellt werden kann.
feature: Admin Workspace, Orders, Products, Storefront
role: Admin
exl-id: b94d06c0-806a-40be-bcd4-d6b8e5e474c3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '385'
ht-degree: 0%
---
# ACSD-49042: Produkt mit unendlicher Rückbestellung kann nicht über die Storefront bestellt werden

Mit dem Patch ACSD-49042 wird das Problem behoben, dass ein Produkt mit unendlicher Rückreihenfolge nicht über die Storefront bestellt werden kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 installiert ist. Die Patch-ID ist ACSD-49042. Beachten Sie, dass das Problem in Adobe Commerce 2.4.5 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.4-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Fehler tritt auf, wenn ein Produkt mit unendlicher Rückreihenfolge nicht über die Storefront bestellt werden kann.

<u>Schritte zur Reproduktion</u>:

1. Legen Sie die folgenden Konfigurationseinstellungen fest:
   * **[!UICONTROL Display Out of Stock Products]** auf *[!UICONTROL Yes]* gesetzt.
   * **[!UICONTROL Backorders]** auf *[!UICONTROL Allow Qty Below 0]* gesetzt.
1. Neue **[!DNL custom stock]** und **[!DNL custom source]** hinzufügen.
1. Weisen Sie **[!DNL custom source]** ein Produkt zu und stellen Sie sicher, dass eine Inventarnummer dafür festgelegt ist (Beispiel: *10*).
1. Öffnen Sie auf der Seite „Produktbearbeitung“ **[!UICONTROL Advanced Inventory]**. Legen Sie die **[!UICONTROL minimum quantity]** im Warenkorb fest (zum Beispiel: *160*). Die Menge muss über dem Lagerbestand liegen.
1. Gehen Sie in die Storefront und kaufen Sie ein Produkt, um eine Reservierung zu erstellen.
1. Ändern Sie **[!UICONTROL product quantity]** in *0*. Der kritische Punkt ist, das Produkt aus dem **[!DNL Admin panel]** zu speichern, wenn eine Reservierung vorliegt.
1. Öffnen Sie **[!UICONTROL product page]** in der Storefront und versuchen Sie, das Produkt zum Warenkorb hinzuzufügen.

<u>Erwartete Ergebnisse</u>:

Es ist möglich, das Produkt zum Warenkorb hinzuzufügen, da Nachbestellungen für eine Menge unter *0* zulässig sind.

<u>Tatsächliche Ergebnisse</u>:

Das Produkt wird als nicht vorrätig angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
