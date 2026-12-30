---
title: 'ACSD-62428: Stock-Statusfehler im Katalogsuchindex'
description: Wenden Sie den Patch ACSD-62428 an, um das Problem zu beheben, dass der Wert „is_out_of_stock“ im Katalogsuchindex falsch festgelegt ist, wenn die SKU nicht als durchsuchbares Attribut festgelegt ist.
feature: Inventory, Catalog Management
role: Admin, Developer
exl-id: 4b9d7e4c-f522-4d75-8fc9-dcf14287d02a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
# ACSD-62428: Stock-Statusfehler im Katalogsuchindex

Der Patch „ACSD-62428“ behebt das Problem, dass `is_out_of_stock` Werte im Katalogsuchindex auf einen falschen Wert eingestellt sind, wenn das SKU-Attribut nicht als durchsuchbar festgelegt ist. Dieser Patch ist ab dem [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 verfügbar. Die Patch-ID ist ACSD-62428. Das Problem wurde planmäßig in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p5

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Wert `is_out_of_stock` im Katalogsuchindex ist auf einen falschen Wert eingestellt, wenn die SKU nicht als durchsuchbares Attribut konfiguriert ist, was zu einer ungenauen Bestandsdarstellung führt.

<u>Schritte zur Reproduktion</u>:

1. Benutzerdefinierte [!UICONTROL Source] und benutzerdefinierte [!UICONTROL Stock] erstellen.
1. Erstellen Sie drei einfache Produkte und weisen Sie deren Inventar dem benutzerdefinierten [!UICONTROL Source] zu. Diese Produkte einer Kategorie zuweisen.
1. *[!UICONTROL Inventory (MSI) Indexer]* auf *[!UICONTROL Update on Save]* festlegen, um die Replikation zu erleichtern.
1. *[!UICONTROL Source Item Status]* auf *[!UICONTROL In Stock]* setzen und *[!UICONTROL Quantity]* zuweisen.
1. Speichern Sie das Produkt.
1. Navigieren Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** und öffnen Sie das Attribut **[!UICONTROL SKU]**.
1. *[!UICONTROL Use In]* auf *[!UICONTROL No]* setzen.
1. Ändern Sie die Produktmenge (stellen Sie sicher, dass sie nicht auf 0 gesetzt ist).
1. Speichern Sie das Produkt.

<u>Erwartete Ergebnisse</u>:

Der Wert `is_out_of_stock` spiegelt den Lagerstatus des Produkts genau wider, auch wenn die SKU kein durchsuchbares Attribut ist.

<u>Tatsächliche Ergebnisse</u>:

Der Wert `is_out_of_stock` ist fälschlicherweise auf 1 gesetzt, und das SKU-Attribut fehlt in den indizierten Daten.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
