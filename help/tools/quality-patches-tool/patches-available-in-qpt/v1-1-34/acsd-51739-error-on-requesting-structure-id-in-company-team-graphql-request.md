---
title: 'ACSD-51739: Fehler bei der Anfrage von „structure_id“ in der GraphQL-Anfrage von „CompanyTeam“'
description: Wenden Sie den Patch „ACSD-51739“ an, um das Adobe Commerce-Problem zu beheben, bei dem ein Fehler zurückgegeben wird, wenn die „structure_id“ in einer GraphQL-Anfrage „CompanyTeam“ angefordert wird.
exl-id: 74c78278-779d-4fb6-ba10-501b25b9f1fe
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '344'
ht-degree: 0%
---
# ACSD-51739: Fehler beim Anfordern von `structure_id` in der `CompanyTeam` GraphQL-Anfrage

Mit dem Patch „ACSD-51739“ wird das Problem behoben, dass ein Fehler zurückgegeben wird, wenn `structure_id` in einer `CompanyTeam` GraphQL-Anfrage angefordert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.34 installiert ist. Die Patch-ID ist ACSD-51739. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Ein Fehler wird zurückgegeben, wenn `structure_id` in einer `CompanyTeam` GraphQL-Anfrage angefordert wird.

<u>Schritte zur Reproduktion</u>

1. Gehen Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL B2B Features]** und setzen Sie *[!UICONTROL Enable Company]* auf *Ja*.
1. Erstellen Sie eine Firma zusammen mit einem Benutzer mit Firmenadministrator.
1. Erstellen Sie einen neuen Kunden (*customer1*) und weisen Sie diesem Kunden die Firma (oben erstellt) zu.
1. Melden Sie sich im Frontend als Admin-Benutzer des Unternehmens an.
1. Erstellen Sie ein Unternehmens-Team und weisen Sie dem Team *customer1* per Drag-and-Drop zu.
1. Führen Sie die folgende Unternehmens-GraphQL-Abfrage aus, die `CompanyTeam` mit `structure_id` enthält:

   ```GraphQL
   query{
       company {
           id
           name
           structure {
               items {
               id
               parent_id
               entity {
                   __typename
                   ... on Customer {
                       firstname
                       lastname
                       email
                       structure_id
                   }
                   ... on CompanyTeam {
                       id
                       name
                       structure_id
                   }
               }
       }
   }
   }
   }
   ```

1. Überprüfen Sie die GraphQL-Antwort.

<u>Erwartete Ergebnisse</u>:

Es werden keine Fehler zurückgegeben, und alle angeforderten Daten sind in der GraphQL-Antwort vorhanden.

<u>Tatsächliche Ergebnisse</u>:

* Die Antwort enthält einen *internen Server-Fehler*.
* `var/log/exception.log` enthält:

  ```yaml
  report.ERROR: Cannot return null for non-nullable field "CompanyTeam.structure_id"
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
