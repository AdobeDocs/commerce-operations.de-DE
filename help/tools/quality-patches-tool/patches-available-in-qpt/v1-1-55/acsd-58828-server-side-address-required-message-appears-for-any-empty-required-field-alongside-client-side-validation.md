---
title: 'ACSD-58828: Server-seitige *Adresse ist erforderlich* -Meldung wird für jedes leere erforderliche Feld neben der Client-seitigen Validierung angezeigt'
description: Wenden Sie den ACSD-58828-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die Server-seitige Validierungsmeldung *address is required* angezeigt wird, wenn ein erforderliches Feld leer gelassen wird, zusammen mit der Client-seitigen Validierungsmeldung.
feature: Shipping/Delivery, Checkout
role: Admin, Developer
exl-id: 6c19773d-cb75-409f-bbd7-78d285a0252a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '328'
ht-degree: 0%
---
# ACSD-58828: Server-seitige *Adresse ist erforderlich*. Neben der Client-seitigen Validierung wird für jedes leere erforderliche Feld eine Meldung angezeigt

Mit dem Patch „ACSD-58828“ wird das Problem behoben, dass die Adresse der Server-seitigen Validierungsmeldung *erforderlich ist*, wenn ein erforderliches Feld leer bleibt, zusammen mit der Client-seitigen Validierungsmeldung angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 installiert ist. Die Patch-ID ist ACSD-58828. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Server-seitige Validierungsmeldung *Adresse ist erforderlich* wird angezeigt, wenn ein erforderliches Feld leer gelassen wird, zusammen mit der Client-seitigen Validierungsmeldung.

Schritte zur Reproduktion:

1. Melden Sie sich als Kunde an.
1. Fügen Sie ein Produkt zum Warenkorb hinzu.
1. Zur Kasse gehen.
1. Lassen Sie die Lieferadresse unverändert.
1. Select die **[!UICONTROL Flat rate]** und **[!UICONTROL Next]** auswählen.
1. **[!UICONTROL My billing and shipping address are the same]** deaktivieren.
1. Fügen Sie eine neue Adresse aus dem Dropdown-Menü hinzu.
1. Lassen Sie ein erforderliches Feld leer und wählen Sie **[!UICONTROL Update]** aus.

Erwartete Ergebnisse:

Die Fehlermeldung beschreibt fehlende oder falsche Informationen, die zum Auschecken erforderlich sind.

Tatsächliche Ergebnisse:

Die Fehleradresse *ist erforderlich. Eingeben und erneut versuchen.* angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
