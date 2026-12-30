---
title: 'ACSD-55610: Teilweise stornierte Bestellung hat falschen Rabattbetrag'
description: Wenden Sie den Patch ACSD-55610 an, um das Adobe Commerce-Problem zu beheben, bei dem eine teilweise stornierte Bestellung einen falschen Rabattbetrag aufweist.
feature: Invoices, Orders, Price Rules, Shopping Cart
role: Admin, Developer
exl-id: b7b94c9d-e027-4601-837b-d70b7ff8bd2c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 591c578b-908e-5b79-a9d3-931dfe60c24c
    internal-label: Invoices
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '330'
ht-degree: 0%
---
# ACSD-55610: Teilweise stornierte Bestellung hat falschen Rabattbetrag

Mit dem Patch ACSD-55610 wird das Problem behoben, dass eine teilweise stornierte Bestellung einen falschen Rabattbetrag aufweist. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.43 installiert ist. Die Patch-ID ist ACSD-55610. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Eine teilweise stornierte Bestellung hat einen falschen Rabattbetrag.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Preisregel für den Warenkorb.

   * *[!UICONTROL Rule Name]*: *Winterschlussverkauf*
   * *[!UICONTROL Active]* = *Ja*
   * *[!UICONTROL Websites]* = *Haupt-Website*
   * Wählen Sie alle Kundengruppen.
   * Select - ein bestimmter Coupon.
   * *[!UICONTROL Coupon Code]*: *WINTER10*
   * *[!UICONTROL Conditions]*: *[!UICONTROL If ALL of these conditions are TRUE]*: *Zwischensumme(ausg. (MwSt.) ist gleich oder größer als 75*
   * *[!UICONTROL Percent of product price discount]* anwenden.
   * *[!UICONTROL Discount Amount]*: *10*
   * *[!UICONTROL Discard subsequent rules]*: *Ja*

1. Erstellen Sie drei Produkte mit Preisen von 100.
1. Die drei Produkte zum Warenkorb hinzufügen.
1. Wenden Sie den Gutschein an.
1. Bestellung aufgeben.
1. Rechnen Sie einen Artikel der Bestellung aus und versenden Sie ihn.
1. Bricht die beiden anderen Elemente ab.
1. Überprüfen Sie die Spalte `base_discount_canceled`.

<u>Erwartete Ergebnisse</u>:

Der Rabattbetrag in `base_discount_cancelled` wird korrekt widergespiegelt.

<u>Tatsächliche Ergebnisse</u>:

`base_discount_cancelled` ist falsch.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
