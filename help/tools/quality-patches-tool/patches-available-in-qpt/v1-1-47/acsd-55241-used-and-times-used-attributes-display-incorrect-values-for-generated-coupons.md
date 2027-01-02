---
title: 'ACSD-55241: **Verwendet** und **Verwendete** Attribute zeigen falsche Werte für generierte Coupons an'
description: Wenden Sie den Patch ACSD-55241 an, um das Adobe Commerce-Problem zu beheben, bei dem die Attribute **Verwendet** und **Verwendet** falsche Werte für generierte Coupons anzeigen
feature: Price Rules
role: Admin, Developer
exl-id: a156f03c-c939-4ea7-bd34-03c2234edbff
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '424'
ht-degree: 0%
---
# ACSD-55241: Die Attribute **Verwendet** und **Mal verwendet** zeigen falsche Werte für generierte Coupons an

Mit dem Patch „ACSD-55241“ wird das Problem behoben, dass die Attribute **Verwendet** und **Verwendet** falsche Werte für generierte Coupons anzeigen. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.47 installiert ist. Die Patch-ID ist ACSD-55241. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Attribute **Verwendet** und **Verwendet** zeigen falsche Werte für generierte Coupons an.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie **[!UICONTROL Cart Price Rules]** aus **[!UICONTROL Admin]** > **[!UICONTROL Marketing]** > **[!UICONTROL Promotion]** und fügen Sie eine Bedingung hinzu, die bei der Bestellung übereinstimmt (Beispiel: Zwischensumme größer als *5$*)

   * Beliebigen Rabatt anwenden.
   * **[!UICONTROL Auto Coupon]** auswählen.
   * Es werden einige Gutscheincodes von **Gutscheincodes verwalten** generiert.
   * Indizieren und bereinigen Sie den Cache.

1. Erstellen Sie eine **[!UICONTROL customer account]** und melden Sie sich beim Frontend an.
1. Fügen Sie ein Produkt mit mehr als *2* Mengen in den Warenkorb ein und wenden Sie einen Gutschein an.
1. Klicken Sie auf **[!UICONTROL Check Out with Multiple Addresses]**.
1. Select gibt für jede Menge eine separate Adresse an, gibt die Bestellung auf und schließt den Checkout-Prozess ab.
1. Beobachten Sie die Bestellsumme von der Administratorin bzw. dem Administrator und sehen Sie sich den angewendeten Rabatt an.
1. Geben Sie eine weitere Bestellung mit einem anderen Coupon auf.
1. Führen Sie den Befehl `php81 bin/Magento queue:consumers: start sales.rule.update.coupon.usage &` aus, um die Verwendung des Gutscheincodes zu aktualisieren.

<u>Erwartete Ergebnisse</u>:

Die richtige Anzahl sollte in den Spalten **Verwendete Zeit** und **Verwendet** mit dem Wert **Ja** für **[!UICONTROL manage coupon]** in den **[!UICONTROL cart price rule]** in der Admin-Liste angezeigt werden.

<u>Tatsächliche Ergebnisse</u>:

Die Anzahl der verwendeten Gutscheincodes wird nicht in der Spalte **Verwendete Zeit** im Gutscheinraster aktualisiert, und die Spalte **Verwendet** zeigt den Wert *Nein*, wenn Sie eine Bestellung mit mehreren Versandadressen aufgeben.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
