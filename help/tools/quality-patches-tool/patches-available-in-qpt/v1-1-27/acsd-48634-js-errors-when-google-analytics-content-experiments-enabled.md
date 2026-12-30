---
title: 'ACSD-48634: [!DNL JS] Fehler, wenn [!DNL Google Analytics Content Experiments] aktiviert ist'
description: Wenden Sie den ACSD-48634-Patch an, um [!DNL JS] Fehler auf einer [!DNL staging]-Aktualisierungsseite zu beheben, wenn [!DNL Google Analytics Content Experiments] aktiviert ist.
feature: Catalog Management, Categories, Console, Page Content
role: Admin
exl-id: 99368346-157f-4283-bb8c-192a62501717
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: c4af0798-d497-5e6b-8380-19812c26d00a
    internal-label: Console
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '393'
ht-degree: 14%
---
# ACSD-48634: [!DNL JS] Fehler, wenn [!DNL Google Analytics Content Experiments] aktiviert ist

Der Patch von ACSD-48634 behebt [!DNL JS] Fehler auf einer Aktualisierungsseite von [!DNL staging], wenn [!DNL Google Analytics Content Experiments] aktiviert ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 installiert ist. Die Patch-ID ist ACSD-48634. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL JS] Fehler treten auf einer [!DNL staging] Aktualisierungsseite auf, wenn [!DNL Google Analytics Content Experiments] aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie in **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL All Stores]** eine zusätzliche Website, einen zusätzlichen Store und **[!UICONTROL Store View]**. Stellen Sie sicher, dass **[!UICONTROL Store View]** *[!UICONTROL Enabled]* ist.
1. Konfigurieren Sie **[!DNL Configure Google Analytics]**, indem Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Google API]** gehen:
   * Für **[!DNL Main]** und zusätzliche Websites [!DNL scope]:
     * **[!UICONTROL Enabled]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Account type]**: *[!UICONTROL Google Tag Manager]*
     * **[!UICONTROL Anonymize IP]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Enable Content Experiments]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Container Id]**: *[!UICONTROL (GTM container ID)]*
     * **[!DNL Uncheck]** *[!UICONTROL Use Default]* für andere Felder, sie jedoch nicht ändern.
   * Für **[!DNL Default Config]** [!DNL scope]:
     * **[!UICONTROL Enabled]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Account type]**: *[!UICONTROL Universal Analytics]*
     * **[!UICONTROL Account Number]**: *[!UICONTROL (Universal Analytics account number)]*
     * **[!UICONTROL Anonymize IP]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Enable Content Experiments]**: *[!UICONTROL Yes]*
1. Deaktivieren Sie **[!DNL Configure Google Analytics]** auf **[!DNL Default Config]** [!DNL scope], indem Sie **[!UICONTROL Enable]** von *[!UICONTROL Yes]* zu *[!UICONTROL No]* ändern. Achten Sie darauf, nichts anderes zu ändern!
1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.
1. Erstellen und bearbeiten Sie beliebige **[!UICONTROL category]** und fügen Sie dafür ein geplantes Update hinzu:
   * Beliebiger Name, Startdatum in der Zukunft, Enddatum in der Zukunft und Änderungen in **[!UICONTROL category]** ([!UICONTROL For Example]: *[!UICONTROL disable category]*).
1. Speichern Sie die Aktualisierung und überprüfen Sie [!DNL browser developer console] auf Fehler.

<u>Erwartete Ergebnisse</u>:

Keine [!DNL JS] Fehler und die Änderungen am Update [!DNL staging] wurden erfolgreich gespeichert.

<u>Tatsächliche Ergebnisse</u>:

[!DNL JS] Fehler sind in der Konsole sichtbar, das Formular ist fehlerhaft, und [!DNL spinner] wird nach dem Speichern nie deaktiviert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
