---
title: 'ACSD-47076: [!DNL Vimeo] Videos können nicht in der Storefront wiedergegeben werden'
description: Wenden Sie den Patch „ACSD-47076“ an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL Vimeo] Videos nicht in der Storefront wiedergegeben werden können.
feature: Storefront
role: Admin
exl-id: 156b961b-e507-44fe-9b26-d73136e336a9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '280'
ht-degree: 0%
---
# ACSD-47076: [!DNL Vimeo] Videos können nicht in der Storefront wiedergegeben werden

Der Patch ACSD-47076 behebt das Problem, dass [!DNL Vimeo] Videos nicht in der Storefront wiedergegeben werden können. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.21 installiert ist. Die Patch-ID ist ACSD-47076. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.1 - 2.4.3-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL Vimeo] Videos können nicht in der Storefront wiedergegeben werden.

<u>Schritte zur Reproduktion</u>:

1. Hinzufügen eines [!DNL Vimeo]-Videos zu einem Produkt auf der Commerce-Seite [!UICONTROL Admin] > **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > Produktbearbeitungsseite > **[!UICONTROL Images and Videos]**.
1. Öffnen Sie das Produkt in der Storefront und spielen Sie das Video ab.

<u>Erwartete Ergebnisse</u>:

Das Video [!DNL Vimeo] kann abgespielt werden.

<u>Tatsächliche Ergebnisse</u>:

Das Video [!DNL Vimeo] kann nicht in der Storefront wiedergegeben werden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
