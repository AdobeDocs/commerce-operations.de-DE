---
title: 'ACSD-60234: [!DNL PayPal] zeigt bei Anwendung eines Rabatts einen falschen Betrag an'
description: Wenden Sie den Patch „ACSD-60234“ an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL PayPal] einen falschen Betrag anzeigt, wenn der Rabatt über die Zahlungsmethode angewendet wird.
feature: Products, Configuration
role: Admin, Developer
exl-id: 2ce7bde5-02a4-4989-80d6-ab1be0ca5fe9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-wordcount: '364'
ht-degree: 0%
---
# ACSD-60234: [!DNL PayPal] zeigt bei Anwendung des Rabatts einen falschen Betrag an

Der Patch „ACSD-60234“ behebt das Problem, dass [!DNL PayPal] einen falschen Betrag anzeigt, wenn der Rabatt über die Zahlungsmethode angewendet wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.51 installiert ist. Die Patch-ID ist ACSD-60234. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.5.0 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL PayPal] zeigt einen falschen Betrag an, wenn der Rabatt über die Zahlungsmethode angewendet wird.

<u>Schritte zur Reproduktion</u>:

1. *[!DNL PayPal Express]* in **[!UICONTROL Stores]** > **[!UICONTROL Config]** > **[!UICONTROL Sales]** > **[!UICONTROL Payment methods]** > **[!DNL PayPal]** > **[!UICONTROL Express checkout]** konfigurieren.
   * [!UICONTROL Enable In-Context Checkout] kann [!UICONTROL Yes] oder [!UICONTROL NO] sein, das Problem wird in beiden Szenarien reproduziert.
1. Erstellen Sie eine *[!UICONTROL Cart Rule]* in **[!UICONTROL Marketing]** > **[!UICONTROL Promotions]** > **[!UICONTROL Cart Price Rules]** > **[!UICONTROL Add New Rule]**.
   * Bedingung: Wenn alle diese Bedingungen erfüllt sind: *[!UICONTROL Payment Method]* ist *[!DNL PayPal Express Checkout]*.
   * Aktionen: Alle Aktionen.
1. Erstellen Sie ein Produkt.
1. Gehen Sie zur Storefront, fügen Sie das Produkt zum Warenkorb hinzu und gehen Sie dann zum Schritt **[!UICONTROL Payment Method]** an der Kasse.
1. Wählen Sie *[!DNL PayPal Express]* aus und überprüfen Sie, ob der Rabatt korrekt angewendet wurde.
1. Klicken Sie auf die Schaltfläche **[!DNL PayPal]**.
1. Melden Sie sich an und beobachten Sie den Inhalt des Popup-Fensters.

<u>Erwartete Ergebnisse</u>:

Der an [!DNL PayPal] zu zahlende Betrag umfasst den Rabatt so, wie er sich im Warenkorb befindet.

<u>Tatsächliche Ergebnisse</u>:

Der zu zahlende Gesamtbetrag beinhaltet nicht den Rabatt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
