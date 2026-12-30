---
title: 'ACSD-51358: Zeitplanaktualisierungen fehlen'
description: Wenden Sie den ACSD-51358 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem Änderungen an der geplanten Aktualisierung ohne Enddatum dazu führen, dass andere geplante Aktualisierungen in derselben Entität entfernt werden.
feature: Staging
role: Admin, Developer
exl-id: 6e2e598b-72f1-4f00-a989-3f75bf65f8f0
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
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
source-wordcount: '340'
ht-degree: 0%
---
# ACSD-51358: Zeitplanaktualisierungen fehlen

Mit dem Patch „ACSD-51358“ wird das Problem behoben, dass Änderungen an der geplanten Aktualisierung ohne Enddatum dazu führen, dass andere geplante Aktualisierungen in derselben Entität entfernt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.35 installiert ist. Die Patch-ID ist ACSD-51358. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Änderungen an geplanten Aktualisierungen ohne Enddatum führen dazu, dass andere geplante Aktualisierungen in derselben Entität entfernt werden.

<u>Schritte zur Reproduktion</u>:

1. **[!UICONTROL scheduled update]** ohne Enddatum erstellen (*Update 1*).
1. Erstellen Sie eine neue **[!UICONTROL scheduled update]** mit demselben Startdatum wie die erste Aktualisierung, fügen Sie jedoch den nächsten Tag und das Enddatum hinzu (*Update 2*).
1. Bearbeiten Sie **[!UICONTROL scheduled update]**, die in Schritt 1 (*update 1*) erstellt wurden, und speichern Sie die Änderungen.

<u>Erwartete Ergebnisse</u>

Das (*Update 2*) sollte in der Liste **[!UICONTROL schedule update]** bleiben, wenn das (*Update 1*) bearbeitet wird.

<u>Tatsächliche Ergebnisse</u>

Das (*Update 2*) wurde aus der Liste **[!UICONTROL schedule update]** entfernt, wenn das (*Update 1*) bearbeitet wird.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
