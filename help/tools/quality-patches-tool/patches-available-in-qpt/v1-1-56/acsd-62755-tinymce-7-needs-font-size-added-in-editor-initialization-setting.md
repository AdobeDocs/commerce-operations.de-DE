---
title: 'ACSD-62755: [!DNL TinyMCE] 7 benötigt Schriftgröße und Schriftart, die zu den Editor-Initialisierungseinstellungen hinzugefügt werden'
description: Wenden Sie den ACSD-62755-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL TinyMCE] 7 erfordert, dass *Schriftgröße* und *Schriftfamilie* ausdrücklich in den Editor-Initialisierungseinstellungen hinzugefügt werden.
feature: Page Content, Page Builder, Admin Workspace
role: Admin, Developer
exl-id: f61dc7b6-ac6b-45eb-a0a2-f3f0bff4422b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: ed510963-0b8c-4764-86f6-f3c7735bc334
    internal-label: Page Builder
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
source-wordcount: '269'
ht-degree: 0%
---
# ACSD-62755: [!DNL TinyMCE] 7 benötigt Schriftgröße und Schriftart, die zu den Editor-Initialisierungseinstellungen hinzugefügt werden

Mit dem Patch „ACSD-62755“ wird das Problem behoben, dass für [!DNL TinyMCE] 7 *die Selektoren für Schriftgröße* und *Schriftfamilie* in den Editor-Initialisierungseinstellungen speziell hinzugefügt werden müssen. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 installiert ist. Die Patch-ID ist ACSD-62755. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p10

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p11, 2.4.5-p10, 2.4.6-p8, 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL TinyMCE] 7 erfordert, dass *Selektoren für Schriftgröße* und *Schriftfamilie* speziell in den Editor-Initialisierungseinstellungen hinzugefügt werden.

<u>Schritte zur Reproduktion</u>:

Wechseln Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > **[!UICONTROL Content]** und wählen Sie *[!UICONTROL Show Editor]* aus.

<u>Erwartete Ergebnisse</u>:

Die Selektoren *Schriftgröße* und *Schriftfamilie* sind im WYSIWYG-Editor sichtbar.

<u>Tatsächliche Ergebnisse</u>:

Der *Schriftgrößenselektor* fehlt im WYSIWYG-Editor.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
