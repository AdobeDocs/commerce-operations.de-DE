---
title: 'ACSD-66179: Das Stornieren einer Rechnung mit dem Zahlungstyp [!UICONTROL Not Capture] führt zu einer 404-Fehlerseite'
description: Wenden Sie den Patch ACSD-66179 an, um das Adobe Commerce-Problem zu beheben, bei dem die Stornierung einer Rechnung mit dem Zahlungstyp [!UICONTROL Not Capture] zu einer 404-Fehlerseite führte.
feature: Orders, Payments
role: Admin, Developer
type: Troubleshooting
exl-id: a7c1827d-fe28-40e2-9ec6-a04b4a5d33ee
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
source-wordcount: '300'
ht-degree: 0%
---
# ACSD-66179: Das Stornieren einer Rechnung mit dem Zahlungstyp [!UICONTROL Not Capture] führt zu einer 404-Fehlerseite

Mit dem Patch „ACSD-66179“ wird das Problem behoben, dass das Stornieren einer Rechnung, die mit dem Zahlungstyp *[!UICONTROL Not Capture]* erstellt wurde, zu einer 404-Fehlerseite führte. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 installiert ist. Die Patch-ID ist ACSD-66179. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p11 - 2.4.4-p14, 2.4.5-p10 - 2.4.5-p13, 2.4.6-p8 - 2.4.6-p11, 2.4.7-p3 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das Stornieren einer Rechnung, die mit dem Zahlungstyp *[!UICONTROL Not Capture]* erstellt wurde, führt zu einer 404-Fehlerseite.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Bestellung mit einer Zahlungsmethode wie PayPal Express Checkout.
1. Rechnung erstellen. **[!UICONTROL Amount]** auf *[!UICONTROL Not Capture]* setzen und die Rechnung übermitteln.
1. Öffnen Sie die erstellte Rechnung und wählen Sie **[!UICONTROL Cancel]** aus.

<u>Erwartete Ergebnisse</u>:

1. Die Rechnung wurde erfolgreich storniert.
1. Eine Erfolgsmeldung wird angezeigt: *Sie haben die Rechnung storniert.*

<u>Tatsächliche Ergebnisse</u>:

Eine 404-Fehlerseite wird angezeigt: *Seite nicht gefunden.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
