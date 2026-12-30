---
title: 'ACSD-49835: Kontrollkästchen [!UICONTROL Use Default Value] wurde nicht gespeichert'
description: Wenden Sie den Patch ACSD-49835 an, um das Adobe Commerce-Problem zu beheben, bei dem das Kontrollkästchen [!UICONTROL Use Default Value] für ein Mehrfachauswahlattribut nicht korrekt auf Store-Ebene gespeichert wird.
feature: Storefront
role: Admin
exl-id: e8d5a95f-b17d-49fc-a6d3-e03554667438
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
source-wordcount: '319'
ht-degree: 0%
---
# ACSD-49835: Kontrollkästchen [!UICONTROL Use Default Value] wurde nicht gespeichert

Mit dem Patch „ACSD-49835“ wird das Problem behoben, dass das Kontrollkästchen [!UICONTROL Use Default Value] für ein Attribut mit Mehrfachauswahl auf Store-Ebene nicht korrekt gespeichert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 installiert ist. Die Patch-ID ist ACSD-49835. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das Kontrollkästchen [!UICONTROL Use Default Value] wurde für ein Attribut mit Mehrfachauswahl auf Store-Ebene nicht korrekt gespeichert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine **[!UICONTROL Multiple-select Attribute]** in **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** und fügen Sie sie einem Attributsatz hinzu.
1. Zu einer **[!UICONTROL Product]** wechseln und **[!UICONTROL Values]** in **[!UICONTROL All Store Views (Default Scope)]** speichern.
1. Wechseln Sie zu einer bestimmten **[!UICONTROL Store View Scope]** und speichern Sie das Produkt.
1. Wechseln Sie zu **[!UICONTROL Store View Scope]** und aktivieren Sie das Kontrollkästchen **[!UICONTROL Use Default Value]**.

<u>Erwartete Ergebnisse</u>:

Mehrfachauswahl-Attributwerte werden beim Aktivieren des Kontrollkästchens [!UICONTROL Use Default Value] in [!UICONTROL Store View Scope] ordnungsgemäß gespeichert.

<u>Tatsächliche Ergebnisse</u>:

Mehrfachauswahl-Attributwerte werden beim Aktivieren des Kontrollkästchens [!UICONTROL Use Default Value] in [!UICONTROL Store View Scope] nicht ordnungsgemäß gespeichert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
