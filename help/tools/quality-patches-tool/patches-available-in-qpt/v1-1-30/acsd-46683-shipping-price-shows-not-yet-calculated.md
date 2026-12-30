---
title: 'ACSD-46683: Versandpreis wird angezeigt *Noch nicht berechnet*'
description: Wenden Sie den Patch ACSD-46683 an, um das Adobe Commerce-Problem zu beheben, bei dem der Versandpreis „Noch nicht berechnet“ anzeigt.
feature: Marketing Tools, Orders, Shipping/Delivery
role: Admin
exl-id: ebd79187-2835-403b-945d-80ac34d6fb9c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '440'
ht-degree: 0%
---
# ACSD-46683: Versandpreis zeigt *Noch nicht berechnet*

Der Patch „ACSD-46683“ behebt das Problem, dass der Versandpreis *Noch nicht berechnet* anzeigt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 installiert ist. Die Patch-ID ist ACSD-46683. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Versandpreis zeigt *Noch nicht berechnet*.

<u>Voraussetzungen</u>:

Adobe Commerce Inventory management (MSI)-Module sind installiert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt und setzen Sie seinen Preis auf *$34*.
1. Konfigurieren Sie die Versandmethode Kostenloser Versand .
1. Konfigurieren Sie mindestens eine weitere Versandmethode.
1. Wechseln Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL Cart Price Rules]** und erstellen Sie eine neue Regel:
   * Name = *75more*
   * Coupon = keine
   * Priorität = 1
   * Bedingungen: Zwischensumme ist gleich oder größer als *$75*
   * Aktionen:
     * Auf Versandbetrag anwenden = Ja
     * Nachfolgende Regeln verwerfen = Nein
     * Kostenloser Versand = Für Lieferungen mit passenden Artikeln
1. Erstellen Sie eine weitere Warenkorb-Preisregel:
   * Name = *35off*
   * Priorität = 0
   * Coupon = spezifischer Coupon
   * Couponcode = 35off
   * Aktionen:
     * Anwenden = Prozentsatz des Produktpreisrabatts
     * Rabattbetrag = 35
     * Auf Versandbetrag anwenden = Nein
     * Nachfolgende Regeln verwerfen = Ja
     * Kostenloser Versand = Nein
1. Öffnen Sie die Storefront und fügen Sie drei Produkte zum Warenkorb hinzu, sodass die Zwischensumme 75 USD überschreitet.
1. Zur Kasse als Gast.
1. Wählen Sie im Versandschritt **$0 - Kostenloser Versand** aus und fahren Sie mit dem Zahlungsschritt fort.
1. Überprüfen Sie [!UICONTROL Order Summary] im Zahlungsschritt. Es wird *[!UICONTROL $0 - Free Shipping - Free]* angezeigt.
1. Wenden Sie den Couponcode *35off* an, wird die Zwischensumme aktualisiert und auf weniger als 75 US-Dollar festgelegt.
1. Überprüfen Sie [!UICONTROL Order Summary] auf den Zahlungsschritt.

<u>Erwartete Ergebnisse</u>:

Die folgende Nachricht wird angezeigt: *Die ausgewählte Versandmethode ist nicht verfügbar. Bitte eine andere Versandart für diese Bestellung auswählen.*

<u>Tatsächliche Ergebnisse</u>:

Der Versandpreis wird angezeigt *Noch nicht berechnet*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
