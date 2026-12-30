---
title: 'ACSD-61199: Auf der Registerkarte der CMS-Seite [!UICONTROL Hierarchy] wird keine ordnungsgemäße Baumstruktur angezeigt'
description: Wenden Sie den Patch ACSD-61199 an, um das Adobe Commerce-Problem zu beheben, bei dem auf der Registerkarte *[!UICONTROL Hierarchy]* der CMS-Seite beim Bearbeiten einer CMS-Seite mit einem vorhandenen *[!UICONTROL Hierarchy]* keine geeignete Baumstruktur angezeigt wird.
feature: Page Content
role: Admin, Developer
exl-id: f541d001-9680-431a-9a62-816c2d10b6d5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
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
source-wordcount: '289'
ht-degree: 0%
---
# ACSD-61199: Auf der Registerkarte [!UICONTROL Hierarchy] der CMS-Seite wird keine richtige Baumstruktur angezeigt

Mit dem Patch „ACSD-61199“ wird das Problem behoben, dass auf der Registerkarte *[!UICONTROL Hierarchy]* der CMS-Seite beim Bearbeiten einer CMS-Seite mit einer vorhandenen *[!UICONTROL Hierarchy]* keine ordnungsgemäße Baumstruktur angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54 installiert ist. Die Patch-ID ist ACSD-61199. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Registerkarte *[!UICONTROL Hierarchy]* der CMS-Seite zeigt beim Bearbeiten einer CMS-Seite mit einer vorhandenen *[!UICONTROL Hierarchy]* keine richtige Baumstruktur an.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Neue **[!UICONTROL CMS page]** erstellen. Sie wird zum Website-Stammverzeichnis unter *[!UICONTROL Hierarchy]* hinzugefügt.
1. Speichern Sie die Seite.
1. Navigieren Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Hierarchy]**.
1. Fügen Sie alle anderen vorhandenen Seiten zu *[!UICONTROL Hierarchy]* hinzu.
1. Speichern Sie *[!UICONTROL Hierarchy]*.
1. Navigieren Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Bearbeiten Sie eine der vorhandenen Seiten und öffnen Sie *[!UICONTROL Hierarchy]*.

<u>Erwartete Ergebnisse</u>:

*[!UICONTROL Hierarchy]* wird erwartungsgemäß geladen.

<u>Tatsächliche Ergebnisse</u>:

*[!UICONTROL Hierarchy]* wird nicht in die Registerkarte geladen.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

[[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
