---
title: 'ACSD-52921: Fehler beim Anfordern von Warenkorbdetails von GraphQL für nicht vorrätiges konfigurierbares Produkt'
description: Wenden Sie den ACSD-52921-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem beim Anfordern von Warenkorbdetails von GraphQL für ein nicht vorrätiges konfigurierbares Produkt ein interner Fehler auftritt.
feature: GraphQL, Configuration, Products, Shopping Cart
role: Admin
exl-id: 7790718a-6b86-497e-b1a1-88ba22c3e8ff
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '394'
ht-degree: 0%
---
# ACSD-52921: Fehler beim Anfordern von Warenkorbdetails von GraphQL für nicht vorrätiges konfigurierbares Produkt

Mit dem Patch ACSD-52921 wird das Problem behoben, dass beim Anfordern von Warenkorbdetails von GraphQL für ein nicht vorrätiges konfigurierbares Produkt ein interner Fehler auftritt. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-52921. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Ein interner Fehler tritt beim Anfordern von Warenkorbdetails von GraphQL für ein nicht vorrätiges konfigurierbares Produkt auf.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein konfigurierbares Produkt mit einigen Optionen.
1. Fügen Sie eine Option für das oben konfigurierbare Produkt aus dem Frontend zum Warenkorb hinzu (Gast-Checkout).
1. `[ masked_id ]` für das oben erstellte Angebot aus der Tabelle `[ quote_id_mask ]` Datenbank abrufen.
1. Führen Sie die folgende GraphQL-Abfrage aus, um die obigen Details zum Gästekorb abzurufen.

   Fügen Sie die aus Schritt 3 erhaltene `[ masked_id ]` in die Abfrage ein.

   ```GraphQL
   {
       cart(cart_id: "masked_id") {
           items {
               product {
                   name
                   sku
               }
               ... on ConfigurableCartItem {
                   configurable_options {
                       configurable_product_option_uid
                       option_label
                       configurable_product_option_value_uid
                       value_label
                   }
               }
               quantity
               errors {
                   code
                   message
               }
           }
       }
   }   
   ```

1. Dadurch werden die Angebotsdetails ohne Probleme zurückgegeben.
1. Wechseln Sie zum Backend und aktualisieren Sie die *[!UICONTROL Stock Status]* des konfigurierbaren Produkts auf *[!UICONTROL Out of Stock]*.
1. Führen Sie dieselbe GraphQL-Abfrage aus, wie in Schritt 4.

<u>Erwartete Ergebnisse</u>:

Die Fehlermeldung wird in der Antwort korrekt gesendet/behandelt.

<u>Tatsächliche Ergebnisse</u>:

*500 Interner Server*-Fehler wird als Antwort auf die GraphQL-Abfrage ausgelöst.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur

## Verwandtes Lesen

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im Handbuch [!UICONTROL Quality Patches Tool], ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.
* [Best Practices für das Ändern von Datenbanktabellen](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) im Playbook für die Commerce-Implementierung

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
