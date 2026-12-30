---
title: 'ACSD-67347: Bestellung schlägt fehl mit der Fehlermeldung „Sperrung kann nicht erworben werden“ bei Verwendung von Gutscheincodes'
description: Wenden Sie den ACSD-67347 Patch auf das Adobe Commerce-Problem an, bei dem Bestellungen mit dem Fehler „Keine Sperre möglich“ fehlschlagen, wenn Couponcodes Sonderzeichen enthalten (z. B. BIT/123456) und die Dateisperre aktiviert ist.
feature: Checkout, Shopping Cart
role: Admin, Developer
type: Troubleshooting
exl-id: a439e163-8b09-456c-91bd-6ee67528744e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '335'
ht-degree: 0%
---
# ACSD-67347: Bestellung schlägt fehl mit *Fehler wegen nicht erreichbarer Sperre* bei Verwendung von Gutscheincodes

Mit dem Patch „ACSD-67347“ wird das Problem behoben, dass Bestellungen mit der Fehlermeldung *Keine Sperre* erhalten werden können, wenn Couponcodes Sonderzeichen enthalten (z. B. BIT/123456) und die Dateisperre aktiviert ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID ist ACSD-67347. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p12

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p11 - 2.4.5-p13

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Bestellungen schlagen fehl mit dem Fehler *Sperrung nicht möglich*, wenn Coupons mit Sonderzeichen verwendet werden und die Dateisperrung aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie 2.4-develop.
1. Legen Sie die Dateisperrkonfiguration in der Datei `env.php` fest:

   ```text
   'lock' => [
           'provider' => 'file',
           'config' => [
               'path' => '/Users/awijesooriya/sites/acsd15194dev/locks'
           ]
       ],
   ```

1. Erstellen Sie eine Warenkorbregel mit einem Coupon im Coupon-Code-Format: *BIT/123456*.
1. Erstellen Sie ein einfaches Produkt.
1. Fügen Sie das Produkt zum Warenkorb hinzu und wenden Sie den Gutscheincode an.
1. Fahren Sie mit der Kasse fort und geben Sie die Bestellung auf.

<u>Erwartete Ergebnisse</u>:

Die Bestellungen wurden erfolgreich aufgegeben, da es keine Einschränkungen bei der Erstellung von Gutscheincodes gibt.

<u>Tatsächliche Ergebnisse</u>:

Bestellung nicht möglich. Der folgende Fehler wird angezeigt: *Sperre kann nicht erworben werden.*

```text
File "/Users/test/sites/test/locks/coupon_code_123/abc" cannot be opened Warning!fopen(/Users/test/sites/test/locks/coupon_code_123/abc): Failed to open stream: No such file or directory
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
