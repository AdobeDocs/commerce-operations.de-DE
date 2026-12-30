---
title: 'ACSD-57477: Die Verarbeitung von Verkaufsregeln verlangsamt die Leistung bei Warenkorbanfragen'
description: Wenden Sie den Patch ACSD-57477 an, um das Adobe Commerce-Problem zu beheben, bei dem in einem Projekt mit vielen verfügbaren Produktattributen (z. B. 1000 Attribute), wenn der GraphQL-Vorgang „AddProductsToCart“ mit Variablen ausgeführt wird, Commerce versucht, alle diese Produktattribute zu laden, und Probleme mit der langsamen Leistung des GraphQL-Vorgangs „AddProductsToCart“ verursacht.
feature: GraphQL, Shopping Cart
role: Admin, Developer
type: Troubleshooting
exl-id: 3944b4d4-09c0-49a4-9a7e-8e1758d9d73c
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 0%
---
# ACSD-57477: Die Verarbeitung von Verkaufsregeln verlangsamt die Leistung bei Warenkorbanfragen

Der Patch ACSD-57477 behebt das Problem, dass die Verarbeitung von Verkaufsregeln bei Anfragen im Zusammenhang mit dem Warenkorb zu einer langsamen Leistung führt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID ist ACSD-57477. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.7 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p11

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Verarbeitung von Verkaufsregeln führt bei Anfragen zum Warenkorb zu langsamer Leistung, wenn Sie die Parameter als GraphQL-Variablen senden.

<u>Schritte zur Reproduktion</u>:

1. Fügen Sie 1.000 Produktattribute hinzu.
1. Erstellen Sie mithilfe der GraphQL-Abfrage unten einen Warenkorb.

   ```graphql
   mutation {createEmptyCart}{noformat}
   ```

1. Fügen Sie mithilfe der folgenden GraphQL-Abfrage ein Produkt zum Warenkorb hinzu.

   ```graphql
   mutation AddProductsToCart($cartId: String!, $products: [CartItemInput!]!) {
       addProductsToCart(cartId: $cartId, cartItems: $products) {
         cart {
           id
           __typename
         }
         __typename
       }
     }
   ```

1. Legen Sie diese Variablen fest.

   ```json
   {
     "cartId": "id_here",
     "products": [
       {
         "sku": "product_dynamic_1",
         "parent_sku": "product_dynamic_1",
         "quantity": 1
       }
     ]
   }
   ```

1. Dieses Problem tritt nur auf, wenn Sie die Parameter als GraphQL-Variablen senden. Wenn Sie die -Parameter in die GraphQL-Abfrage selbst einbeziehen, tritt dieses Problem nicht auf.
1. Senden Sie dieselbe **Anfrage zum Warenkorb hinzufügen**, nachdem Sie Parameter zur GraphQL-Abfrage selbst hinzugefügt haben.

   ```graphql
   mutation {
    addProductsToCart(
      cartId: "id_here"
      cartItems:  [
       {
         sku: "product_dynamic_1",
         parent_sku: "product_dynamic_1",
         quantity: 1
       }
     ]
    ) {
      cart {
           id
           __typename
         }
         __typename
    }
   }
   ```

<u>Erwartete Ergebnisse</u>:

Die Leistung des GraphQL-Vorgangs `AddProductsToCart` sollte nicht beeinträchtigt werden.

<u>Tatsächliche Ergebnisse</u>:

Die Leistung des GraphQL-Vorgangs `AddProductsToCart` verschlechtert sich, da alle Produktattribute geladen werden, wenn Parameter als Variablen gesendet werden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch
