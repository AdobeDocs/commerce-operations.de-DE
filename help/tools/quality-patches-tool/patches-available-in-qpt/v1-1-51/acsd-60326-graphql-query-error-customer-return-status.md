---
title: 'ACSD-60326: GraphQL-Abfrage zum Status des Kunden [!UICONTROL Returns] gibt einen Fehler aus'
description: Wenden Sie den Patch „ACSD-60326“ an, um das Adobe Commerce-Problem zu beheben, bei dem in der GraphQL-Abfrage für den Kundenstatus [!UICONTROL Returns] ein Fehler auftritt.
feature: GraphQL, Returns, Customers
role: Admin, Developer
exl-id: 5cfd7e0d-8703-43a0-86d3-e69612347534
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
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
source-wordcount: '435'
ht-degree: 0%
---
# ACSD-60326: GraphQL-Abfrage zum Status des Kunden [!UICONTROL Returns] gibt einen Fehler aus

Der Patch „ACSD-60326“ behebt das Problem, dass in der GraphQL-Abfrage für den Status „Kunde [!UICONTROL Returns]&quot; ein Fehler auftritt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.51 installiert ist. Die Patch-ID ist ACSD-60326. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

GraphQL-Abfrage zum Status des Kunden [!UICONTROL Returns] gibt einen Fehler aus.

<u>Schritte zur Reproduktion</u>:

1. Initialisieren einer neuen Instanz mit Beispieldaten
1. Navigieren Sie in der Seitenleiste von *[!UICONTROL Admin]* zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL RMA Settings]** und setzen Sie **[!UICONTROL Enable RMA on Storefront]** auf *Ja*.
1. Wechseln Sie zu **[!UICONTROL Sales]** > **[!UICONTROL Shipping Settings]** > **[!UICONTROL Origin]** und geben Sie die Adresse ein.
1. Ändern Sie das Kennwort für den Kunden `roni_cost@example.com`.
1. Melden Sie sich beim Admin-Bedienfeld an und geben Sie eine Bestellung für den Kunden `roni_cost@example.com` mit den folgenden Produkten auf:
   * *WSH12-32-Red*
   * *WSH12-32-Purple*
   * *WSH12-32-Green*
1. *[!UICONTROL Invoice]* und *[!UICONTROL Shipment]* für diese Bestellung erstellen.
1. **[!UICONTROL Create Returns]** auswählen.
1. Wechseln Sie zu **[!UICONTROL Return Items]** > **[!UICONTROL Add Items]** und:
   * Select *WSH12-32-Red* und *WSH12-32-Purple*
   * Klicken Sie auf **[!UICONTROL Add Selected Products to returns]**:
     * Satz **[!UICONTROL Requested]** = *1*
     * **[!UICONTROL Return Reason]** auf *außer Dienst* setzen
     * **[!UICONTROL Item Condition]** auf *Geöffnet* festlegen
     * **[!UICONTROL Resolution]** auf *Rückerstattung* setzen
   * Klicken Sie auf **[!UICONTROL Submit Returns]**.
1. Öffnen Sie **[!UICONTROL Returns]** und wählen Sie links **[!UICONTROL Return Items]** aus.
   * Satz **[!UICONTROL Authorized]** = *1* für beide Produkte
   * **[!UICONTROL Status]** als *Autorisiert* für *WSH12-32-Purple* festlegen
   * **[!UICONTROL Status]** als *Verweigert* für *WSH12-32-Red* festlegen
   * Klicken **[!UICONTROL Save]**
1. Erstellen Sie eine neue Bestellung mit denselben Produkten.
1. Erstellen Sie *[!UICONTROL Invoice]*, *[!UICONTROL Shipment]* und *[!UICONTROL Returns]* für dieselben Produkte. Autorisieren Sie beide und fahren Sie bis zum Ende des Prozesses [!UICONTROL Returns] fort.
1. Generieren Sie ein Kunden-Token mithilfe der folgenden GraphQL-Abfrage:

   ```GraphQL
    mutation {
     generateCustomerToken(email: "roni_cost@example.com", password: "password") {
       token
      }
   }
   ```

1. Autorisieren Sie mit dem empfangenen Token und führen Sie die folgende Abfrage durch:

   ```graphql
   {
   customer {
       returns(pageSize: 20, currentPage: 1) {
        total_count
           items {
               uid
               number
               status
               created_at
           }
       }
   }
   }
   ```

<u>Erwartete Ergebnisse</u>:

Die Abfrage zeigt keinen Fehler an. Der Status der zweiten Rückgabe ist nicht *null*.

<u>Tatsächliche Ergebnisse</u>:

Die Abfrage gibt einen internen Server-Fehler zurück:

```json
    {
    "errors": [
        {
            "message": "Internal server error",
            "locations": [
                {
                    "line": 8,
                    "column": 5
                }
            ],
            "path": [
                "customer",
                "returns",
                "items",
                1,
                "status"
            ]
        }
    ],
    "data": {
        "customer": {
            "returns": {
                "total_count": 2,
                "items": [
                    {
                        "uid": "MQ==",
                        "number": "000000001",
                        "status": "PARTIALLY_AUTHORIZED",
                        "created_at": "2024-07-09 10:35:55"
                    },
                    {
                        "uid": "Mg==",
                        "number": "000000002",
                        "status": null,
                        "created_at": "2024-07-09 10:50:02"
                    }
                ]
            }
        }
    }
    } 
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
