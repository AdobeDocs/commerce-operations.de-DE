---
title: 'ACSD-51792: Seite hat kein Impression-Ereignis'
description: Wenden Sie den Patch „ACSD-51792“ an, um das Leistungsproblem von Adobe Commerce zu beheben, bei dem eine Seite nicht das Impression-Ereignis aufweist, wenn Google Tag Manager 4 aktiviert ist.
exl-id: f9465a44-2c65-4af0-b949-1fe1f4a942ae
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '329'
ht-degree: 0%
---
# ACSD-51792: Seite hat kein Impression-Ereignis

Der Patch „ACSD-51792“ behebt das Leistungsproblem, dass eine Seite das Impression-Ereignis nicht aufweist, wenn [!DNL Google Tag Manager] 4 aktiviert ist. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.33 installiert ist. Die Patch-ID ist ACSD-51792. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.5-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Seite verfügt nicht über das Impression-Ereignis, wenn [!DNL Google Tag Manager] 4 aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Google API]**.
1. Integration mit **[!DNL GoogleTag Manager]** konfigurieren.
1. Wechseln Sie zu [Google Tag Assistant](https://tagassistant.google.com/) und führen Sie die Schritte aus, die zum Herstellen einer Verbindung mit Ihrer Website erforderlich sind.
1. Öffnen Sie eine Kategorieseite, die in der Storefront eine Produktliste enthält.
1. Prüfen Sie im Tag-Assistenten-Beobachter, ob das Ereignis „impressions“ auftritt.

<u>Erwartete Ergebnisse</u>:

Das Impression-Ereignis sollte mit allen Produkten auf der Seite beginnen.

<u>Tatsächliche Ergebnisse</u>:

Die Seite verfügt nicht über das Impression-Ereignis im Tag-Assistenten-Beobachter.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
