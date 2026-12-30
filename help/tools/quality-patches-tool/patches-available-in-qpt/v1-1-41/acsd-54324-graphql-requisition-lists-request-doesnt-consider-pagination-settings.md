---
title: 'ACSD-54324: Die Anfrage "GraphQL requisition_lists“ berücksichtigt keine Paginierungseinstellungen'
description: Wenden Sie den Patch „ACSD-54324“ an, um das Adobe Commerce-Problem zu beheben, bei dem die GraphQL-Anfrage „requirement_lists“ die Paginierungseinstellungen nicht berücksichtigt und alle Ergebnisse zurückgibt.
feature: B2B, Customers, GraphQL
role: Admin, Developer
exl-id: 60f82602-1cfc-4523-a50d-46af5d5f10d9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '394'
ht-degree: 0%
---
# ACSD-54324: GraphQL-`requisition_lists`-Anfrage berücksichtigt keine Paginierungseinstellungen

Der Patch „ACSD-54324“ behebt das Problem, dass die GraphQL `requisition_lists`-Anfrage die Paginierungseinstellungen nicht berücksichtigt und alle Ergebnisse zurückgibt. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.41 installiert ist. Die Patch-ID ist ACSD-54324. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die GraphQL-`requisition_lists`-Anfrage berücksichtigt keine Paginierungseinstellungen und gibt alle Ergebnisse zurück.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich bei Admin an und navigieren Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL B2B Features]**.

   * *[!UICONTROL Enable Requisition List]* auf *Ja* setzen.

1. Melden Sie sich beim Frontend an, wechseln Sie vom oberen Menü oder von **[!UICONTROL My Account]** zu **[!UICONTROL My Requisition Lists]** und erstellen Sie mehrere Anforderungen (Beispiel: 7).
1. Nachdem Sie ein Kunden-Token generiert haben, führen Sie die folgende GraphQL-`requisition_lists`-Abfrage für den Kunden aus.

   * Stellen Sie sicher, dass die Seitengröße kleiner ist als die Gesamtzahl der von Ihnen erstellten Anforderungslisten (Beispiel: 4)

   ```graphql
   {
   customer {
   requisition_lists(pageSize: 4, currentPage: 1) {
   items
   
   { uid name description updated_at items_count }
   total_count
   }
   }
   }
   ```

1. Beachten Sie, dass der Wert des Felds `total_count` 7 anzeigt, obwohl er 4 anzeigen sollte.

   Die Anzahl der Elemente zeigt auch 7 an, wenn sie mit der *Seitengröße* übereinstimmen sollte.

<u>Erwartete Ergebnisse</u>:

* Die als *Seitengröße* aufgelistete Zahl wird unter `total_count` zurückgegeben und nicht die Gesamtzahl der Datensätze.
* Die Anzahl der Elemente entspricht der *Seitengröße*.

<u>Tatsächliche Ergebnisse</u>:

Die Gesamtzahl der Datensätze wird unter `total_count` zurückgegeben, selbst wenn *Seitengröße* angegeben ist.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
