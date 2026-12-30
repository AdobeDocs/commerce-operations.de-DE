---
title: 'ACSD-66139: GraphQL-Bestellung schlägt für inaktiven Warenkorb mit dem Fehler „UNDEFINED“ fehl'
description: Wenden Sie den Patch ACSD-66139 an, um das Adobe Commerce-Problem zu beheben, bei dem GraphQL bei der Bestellung eines nicht vorhandenen oder inaktiven Warenkorbs einen NICHT DEFINIERTEN Fehlercode anstelle eines bestimmten zurückgibt, wenn Fehlermeldungen übersetzt werden.
feature: GraphQL
role: Admin, Developer
type: Troubleshooting
exl-id: 5a1a94ca-f274-4098-8b44-d3f1a0ea65a1
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '316'
ht-degree: 0%
---
# ACSD-66139: GraphQL-Bestellung schlägt mit Fehler „UNDEFINED“ für inaktiven Warenkorb fehl

Der Patch ACSD-66139 behebt das Problem, dass GraphQL bei der Bestellung eines nicht vorhandenen oder inaktiven Warenkorbs einen Fehlercode *UNDEFINED* anstelle eines bestimmten zurückgibt, wenn Fehlermeldungen übersetzt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 installiert ist. Die Patch-ID ist ACSD-66139. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

GraphQL gibt beim Aufgeben einer Bestellung für einen nicht vorhandenen oder inaktiven Warenkorb einen Fehlercode *UNDEFINED* anstelle eines bestimmten zurück, wenn die Fehlermeldung übersetzt wird.

<u>Schritte zur Reproduktion</u>:

1. Fügen Sie `app/i18n/Magento/de_DE/de_DE.csv` hinzu und schließen Sie die folgende Fehlerzeichenfolgenübersetzung ein:

```shell
"Could not find a cart with ID ""%masked_cart_id""","Oh noo, we have an UNDEFINED issue, see!",module,Magento_QuoteGraphQl
```

1. Wechseln Sie im Admin-Bedienfeld zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL All Stores]** > **[!UICONTROL Create Store View]**, um eine Store-Ansicht zu erstellen.
1. **[!UICONTROL Code]** auf *test* festlegen.
1. Weisen Sie der neu erstellten Store-Ansicht die Sprache `german` zu.
1. `setup:upgrade` und `setup:static-content:deploy -f` ausführen.
1. Führen Sie die folgende GraphQL-Abfrage mit der Kopfzeile `Store:test` aus:

```graphql
mutation {
    placeOrder(input: { cart_id: "test" }) {
        orderV2 {
            id
            number
        }
    }
}
```

<u>Erwartete Ergebnisse</u>:

Richtige Fehlerantwort:

```graphql
{
    "errors": [
        {
            "message": "Oh noo, we have an UNDEFINED issue, see!",
            "locations": [
                {
                    "line": 2,
                    "column": 2
                }
            ],
            "path": [
                "placeOrder"
            ],
            "extensions": {
                "category": "graphql-input",
                "error_code": "CART_NOT_FOUND"
            }
        }
    ],
    "data": {
        "placeOrder": null
    }
}
```

<u>Tatsächliche Ergebnisse</u>:

Der zurückgegebene `error_code` ist *NICHT DEFINIERT*:

```graphql
{
    "errors": [
        {
            "message": "Oh noo, we have an UNDEFINED issue, see!",
            "locations": [
                {
                    "line": 2,
                    "column": 2
                }
            ],
            "path": [
                "placeOrder"
            ],
            "extensions": {
                "category": "graphql-input",
                "error_code": "UNDEFINED"
            }
        }
    ],
    "data": {
        "placeOrder": null
    }
}
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
