---
title: 'ACSD-62118: Tabelle „sales_order_tax_item“ für B2B-Bestellungen, die mit der Methode [!UICONTROL Purchase Order] aufgegeben wurden, wurde nicht vollständig aktualisiert'
description: Wenden Sie den Patch „ACSD-62118“ an, um das Adobe Commerce-Problem zu beheben, bei dem die Tabelle „sales_order_tax_item“ nicht vollständig aktualisiert wird, wenn B2B-Bestellungen mit der Methode [!UICONTROL Purchase Order] platziert werden.
feature: Purchase Orders, B2B
role: Admin, Developer
exl-id: 8ace73ad-f5a5-47ab-aca7-62c818775d2f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '366'
ht-degree: 0%
---
# ACSD-62118: Tabelle `sales_order_tax_item` für B2B-Bestellungen, die mit der Methode [!UICONTROL Purchase Order] aufgegeben wurden, wurde nicht vollständig aktualisiert

Der Patch „ACSD-62118“ behebt das Problem, dass die Tabelle `sales_order_tax_item` nicht vollständig aktualisiert wird, wenn eine B2B-Bestellung mit der Methode *[!UICONTROL Purchase Order]* aufgegeben wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-62118. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Wenn B2B-Bestellungen mit der Methode *[!UICONTROL Purchase Order]* aufgegeben werden, wird die Tabelle `sales_order_tax_item` nicht vollständig aktualisiert. Dieses Problem betrifft Steuerberechnungen und die Auftragsverarbeitung. Insbesondere ist das Array `applied_taxes` bei der Abfrage der Bestellung über die API leer, und sowohl `tax_item_amount` als auch `tax_item_percent` sind NULL.

<u>Schritte zur Reproduktion</u>:

1. Steuerregeln sowohl für **[!UICONTROL Product]** als auch für **[!UICONTROL Shipping]** hinzufügen.
1. Aktivieren Sie die Methode **[!UICONTROL Purchase Order]** in den Unternehmenseinstellungen.
1. Melden Sie sich als Admin-Benutzerin bzw. -Benutzer des Unternehmens an.
1. Platzieren Sie eine **[!UICONTROL Purchase Order]** mit einer Offline-Zahlungsmethode.
1. Nachdem [!UICONTROL Purchase Order] automatisch genehmigt und in eine Bestellung konvertiert wurde, überprüfen Sie die Steuerdaten in der Tabelle `sales_order_tax_item` und über die REST-API.

<u>Erwartete Ergebnisse</u>:

* Die Tabelle `sales_order_tax_item` sollte `tax_item` Daten enthalten.
* Das Array `applied_taxes` sollte in der API-Antwort für Bestellungen die richtigen Steuerinformationen anzeigen, ähnlich wie bei anderen Zahlungsmethoden (z. B. Scheck-/Zahlungsanweisung).

<u>Tatsächliche Ergebnisse</u>:

* Die Tabelle `sales_order_tax_item` enthält keine `tax_item`-Daten.
* Die Arrays `applied_taxes` und `item_applied_taxes` sind in der API-Antwort für *[!UICONTROL Purchase Order]* leer.
* Bei Verwendung der Zahlungsmethode *[!UICONTROL Purchase Order]* werden keine Steuerdaten angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
