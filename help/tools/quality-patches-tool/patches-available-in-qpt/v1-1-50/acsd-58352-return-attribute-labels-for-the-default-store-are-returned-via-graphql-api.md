---
title: 'ACSD-58352: Rückgabe-Attributbeschriftungen für den Standardspeicher werden über die API [!DNL GraphQL] zurückgegeben'
description: Wenden Sie den Patch ACSD-58352 an, um das Adobe Commerce-Problem zu beheben, bei dem Rückgabeattributbeschriftungen für den Standardspeicher über die API [!DNL GraphQL] zurückgegeben werden, wenn in der Anfragekopfzeile eine nicht standardmäßige Speicheransicht angegeben ist.
feature: GraphQL, Returns
role: Admin, Developer
exl-id: e513039e-42cd-4dac-963b-3068ba8bf7ee
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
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
source-wordcount: '358'
ht-degree: 0%
---
# ACSD-58352: Rückgabe-Attributbeschriftungen für den Standardspeicher werden über die API [!DNL GraphQL] zurückgegeben

Mit dem Patch „ACSD-58352“ wird das Problem behoben, dass Rückgabeattributbeschriftungen für den Standardspeicher über die API [!DNL GraphQL] zurückgegeben werden, wenn in der Anfragekopfzeile eine nicht standardmäßige Speicheransicht angegeben ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 installiert ist. Die Patch-ID ist ACSD-58352. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Rückgabeattributbeschriftungen für den Standardspeicher werden über die API [!DNL GraphQL] zurückgegeben.

<u>Schritte zur Reproduktion</u>:

1. Aktivieren Sie **[!UICONTROL Return Merchandising Authorization]**.
1. Erstellen Sie eine *[!UICONTROL Additional Store]* und eine *[!UICONTROL Store View]* unter der Standard-Website.
1. Bearbeiten Sie das Rückgabeattribut **[!UICONTROL Reason for Return]** und fügen Sie Beschriftungen für alle Store-Ansichten hinzu.
1. *[!UICONTROL Order]* erstellen.
1. Erstellen Sie eine *[!UICONTROL Return]* für diese Bestellung. Stellen Sie sicher, dass sich *[!UICONTROL Return]* im Status *[!UICONTROL Pending]* befindet.
1. Senden einer Kunden-[!DNL GraphQL]-Abfrage mit der angegebenen nicht standardmäßigen [!UICONTROL Store View] in der Kopfzeile:

   ```graphql
   query {
       customer {
           returns {
               items {
                   items {
                       custom_attributes {
                           label
                           value
                       }
                   }
               }
           }
       }
   }
   ```

1. Beobachten Sie die Antwort.

<u>Erwartete Ergebnisse</u>

Die Rückgabekennzeichnungen in der Antwort [!DNL GraphQL] gelten für das im Anfrage-Header festgelegte [!UICONTROL Store View].

<u>Tatsächliche Ergebnisse</u>:

Rückgabekennzeichnungen in der Antwort [!DNL GraphQL] gelten für den Standardwert [!UICONTROL Store View].

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
