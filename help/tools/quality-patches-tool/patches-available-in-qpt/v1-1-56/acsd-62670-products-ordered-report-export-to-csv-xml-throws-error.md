---
title: 'ACSD-62670: [!UICONTROL Ordered Products Report]-Export in CSV und XML gibt 404-Fehler zurück'
description: Wenden Sie den Patch „ACSD-62670“ an, um das Adobe Commerce-Problem zu beheben, bei dem das Exportieren von "[!UICONTROL Ordered Products Report]" in CSV und XML einen Fehler auslöst.
feature: Reporting, Admin Workspace, Data Import/Export
role: Admin, Developer
exl-id: 99d77ddd-4fb3-4eda-8771-62c0e25f49d1
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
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
source-wordcount: '256'
ht-degree: 0%
---
# ACSD-62670: Fehler beim Exportieren von *[!UICONTROL Ordered Products Report]* in CSV und XML-Auslösern

Der Patch „ACSD-62670“ behebt das Problem, dass beim Exportieren von *[!UICONTROL Ordered Products Report]* in CSV und XML ein Fehler auftritt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=de) 1.1.56 installiert ist. Die Patch-ID ist ACSD-62670. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p11, 2.4.5-p10, 2.4.6-p8, 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Export von *[!UICONTROL Ordered Products Report]* in CSV und XML löst einen Fehler aus.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zum Bedienfeld *Admin* und navigieren Sie zu **[!UICONTROL Reports]** > **[!UICONTROL Products]** > **[!UICONTROL Ordered]**.
1. Versuchen Sie, entweder CSV- oder Excel-Dateien zu exportieren.

<u>Erwartete Ergebnisse</u>:

Berichte werden fehlerfrei exportiert.

<u>Tatsächliche Ergebnisse</u>:

Der Export von *[!UICONTROL Ordered Products Report]* führt zu Fehler 404.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
