---
title: 'ACSD-58566: Interner GraphQL-Server-Fehler bei Bestellkommentaren'
description: Wenden Sie den Patch ACSD-58566 an, um das Adobe Commerce-Problem zu beheben, bei dem GraphQL bei der Abfrage des Felds „created_at“ in der Mutation „addPurchaseOrderComment“ einen internen Server-Fehler zurückgibt.
feature: B2B, Purchase Orders, GraphQL
role: Admin, Developer
exl-id: 6d051f57-7a2f-44a5-a1c9-834917ed986c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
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
source-wordcount: '295'
ht-degree: 0%
---
# ACSD-58566: Interner GraphQL-Server-Fehler bei Bestellkommentaren

Der Patch „ACSD-58566“ behebt das Problem, dass die Abfrage des Felds `created_at` in der Mutation `addPurchaseOrderComment` einen Nullwert anstelle des erwarteten Datums-/Uhrzeitwerts zurückgibt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 installiert ist. Die Patch-ID ist ACSD-58566. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

GraphQL gibt bei der Abfrage des Felds `created_at` in der `addPurchaseOrderComment`-Mutation einen internen Server-Fehler zurück.

<u>Voraussetzungen</u>:

B2B-Module werden installiert und Firmen- und Bestellungen sind aktiviert.

<u>Schritte zur Reproduktion</u>:

1. Generieren eines Kunden-Tokens für einen Firmenbenutzer.
1. Führen Sie die folgende Abfolge von GraphQL-Anfragen durch:
   1. Erstellen Sie einen *Warenkorb* mit `customerCart`.
   1. Fügen Sie mit `addProductsToCart` ein Produkt zum *Warenkorb* hinzu.
   1. Bestellung mit `placePurchaseOrder` aufgeben.
   1. Fügen Sie der Bestellung einen Kommentar hinzu, indem Sie `addPurchaseOrderComment` verwenden.

   ```graphql
   mutation {
       addPurchaseOrderComment(
           input: { purchase_order_uid: "MQ==", comment: "Looks good to me" }
   ) {
           comment {
               uid
               created_at
               author {
                   firstname
                   lastname
                   email
               }
               text
           }
       }
   }
   ```

<u>Erwartete Ergebnisse</u>:

Das Feld `created_at` gibt den Datums-/Uhrzeitwert des Bestellkommentars zurück.

<u>Tatsächliche Ergebnisse</u>:

Zeigt null anstelle des Datums `created_at` an.

```json
{
  "errors": [
    {
      "message": "Internal server error",
      "locations": [
        {
          "line": 10,
          "column": 1
        }
      ],
      "path": [
        "addPurchaseOrderComment",
        "comment",
        "created_at"
      ]
    }
  ],
  "data": {
    "addPurchaseOrderComment": null
  }
}
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

[[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
