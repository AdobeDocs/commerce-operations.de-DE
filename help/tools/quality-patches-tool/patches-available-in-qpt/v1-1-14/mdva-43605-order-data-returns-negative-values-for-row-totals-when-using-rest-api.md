---
title: 'MDVA-43605: Bestelldaten geben bei Verwendung der REST-API negative Werte für Zeilensummen zurück'
description: Der Patch MDVA-43605 behebt das Problem, dass die Bestelldaten bei Verwendung der REST-API negative Werte für Zeilensummen zurückgeben. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.14 installiert ist. Die Patch-ID lautet MDVA-43605. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.
feature: REST, Orders
role: Admin
exl-id: f27439a6-eeee-4176-9ac9-98220752db3f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '513'
ht-degree: 0%
---
# MDVA-43605: Bestelldaten geben bei Verwendung der REST-API negative Werte für Zeilensummen zurück

Der Patch MDVA-43605 behebt das Problem, dass die Bestelldaten bei Verwendung der REST-API negative Werte für Zeilensummen zurückgeben. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.14 installiert ist. Die Patch-ID lautet MDVA-43605. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.1 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Bestelldaten geben bei Verwendung der REST-API negative Werte für Zeilensummen zurück.

<u>Schritte zur Reproduktion</u>:

1. Kostenlosen Versand aktivieren.
1. Navigieren Sie zu **Konfiguration** > **Katalog** > **Preis** > und legen Sie Katalogpreisbereich = Website fest.
1. Navigieren Sie zu **Konfiguration** > **Umsatz** > **Steuer** und aktualisieren Sie:
   * Steuerklasse für den Versand = steuerpflichtige Waren
   * Berechnungsparameter:
     * Katalogpreis = inkl. MwSt
     * Versandpreis = inkl. Preis
     * Preisnachlass = inkl. Steuer
   * Einstellungen für die Preisanzeige: Einschließlich Steuer (alle Felder)
   * Anzeigeeinstellungen für den Warenkorb: Einschließlich Steuer (alle Felder)
   * Bestellungen, Rechnungen, Gutschriften:
     * Versandbetrag anzeigen = einschließlich MwSt
1. Steuersatz für USA erstellen (Bundesland = &#39;*&#39;), Steuersatz Prozent = 24,00
1. Erstellen Sie eine Steuerregel mit dem obigen Steuersatz.
1. Erstellen Sie eine Warenkorb-Preisregel mit einem bestimmten Coupon und Rabatt = 50 $ des Festbetrags für den gesamten Warenkorb.
1. Erstellen Sie vier Produkte zu folgenden Preisen: $8.90, $5.90, $6.90 und $5.95.
1. Erstellen Sie eine Admin-Bestellung mit vier dieser Produkte unter Verwendung des im vorherigen Schritt erstellten Couponcodes. Verwenden Sie den kostenlosen Versand.
1. Die Zahlung sollte nicht erforderlich sein, da der Couponcode die Gesamtsumme des Warenkorbs abdeckt.
1. Rufen Sie die gerade über den REST-API-Endpunkt erstellte Reihenfolge ab:

   ```json
   GET rest/V1/orders/1
   ```

<u>Erwartete Ergebnisse</u>:

Die Werte `base_row_total` und `base_row_total_incl_tax` in der Antwort sind null.

<u>Tatsächliche Ergebnisse</u>:

Die Felder `base_row_total` und `base_row_total_incl_tax` in der Antwort haben negative Werte.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
