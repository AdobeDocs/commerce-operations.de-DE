---
title: 'ACSD-66118: Durch die Aktualisierung von [!UICONTROL Store View Code] werden [!UICONTROL Design Configuration] Einstellungen gelöscht, wenn [!UICONTROL Configuration Cache] nicht aktualisiert wird'
description: Wenden Sie den Patch „ACSD-66118“ an, um das Adobe Commerce-Problem zu beheben, bei dem beim Aktualisieren von [!UICONTROL Store View Code] die [!UICONTROL Design Configuration] (Design- und benutzerdefinierte Einstellungen) gelöscht werden, wenn die [!UICONTROL Configuration Cache] nicht ordnungsgemäß aktualisiert wird.
feature: Cache, Configuration, Themes
role: Admin, Developer
type: Troubleshooting
exl-id: ecfdff54-99e0-4dbe-a0bb-80f60aafc7b6
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 8b440f30-6794-5ed6-981f-391de4e9b0cc
    internal-label: Themes
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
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
source-wordcount: '288'
ht-degree: 0%
---
# ACSD-66118: Durch die Aktualisierung von **[!UICONTROL Store View Code]** werden **[!UICONTROL Design Configuration]** Einstellungen gelöscht, wenn **[!UICONTROL Configuration Cache]** nicht aktualisiert wird

Der Patch „ACSD-66118“ behebt das Problem, dass bei Aktualisierung von **[!UICONTROL Store View Code]** die **[!UICONTROL Design Configuration]**-Einstellungen gelöscht werden, wenn **[!UICONTROL Configuration Cache]** nicht aktualisiert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 installiert ist. Die Patch-ID ist ACSD-66118. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

**[!UICONTROL Design Configuration]** Einstellungen (z. B. Design- und benutzerdefinierte Einstellungen) werden beim Aktualisieren des Felds **[!UICONTROL Store View Code]** gelöscht, wenn das Feld **[!UICONTROL Configuration Cache]** nicht aktualisiert wird.

<u>Schritte zur Reproduktion</u>:

1. Beim Bedienfeld **[!UICONTROL Admin]** anmelden.
2. Navigieren Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL All Stores]**.
3. Bearbeiten Sie eine Store-Ansicht, in der ein benutzerdefiniertes Design in **[!UICONTROL Content]** > *[!UICONTROL Design]* > **[!UICONTROL Configuration]** konfiguriert ist.
4. Feld **[!UICONTROL Code]** ändern (z. B. von `storeview_1` zu `storeview_main`).
5. Klicken Sie auf **[!UICONTROL Save Store View]**, um die Änderungen zu speichern.
6. Aktualisieren oder öffnen Sie die Seite **[!UICONTROL Content]** > *[!UICONTROL Design]* > **[!UICONTROL Configuration]** für die aktualisierte Seite **[!UICONTROL Store View]** erneut, und es wird kein Design ausgewählt.

<u>Erwartete Ergebnisse</u>:

Nach dem Aktualisieren von **[!UICONTROL Store View Code]** sollte **[!UICONTROL Design Configuration]** (einschließlich des Designs und der benutzerdefinierten Einstellungen) intakt bleiben.

<u>Tatsächliche Ergebnisse</u>:

**[!UICONTROL Design Configuration]** wird gelöscht. Das Design wird auf den Standard zurückgesetzt und benutzerdefinierte Einstellungen gehen verloren.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
