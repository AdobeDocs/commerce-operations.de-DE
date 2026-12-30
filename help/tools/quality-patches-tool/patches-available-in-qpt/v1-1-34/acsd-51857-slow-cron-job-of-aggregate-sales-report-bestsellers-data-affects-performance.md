---
title: 'ACSD-51857: Langsamer Cron-Vorgang von „aggregate_sales_report_bestsellers_data“ wirkt sich auf die Leistung aus'
description: Wenden Sie den Patch ACSD-51857 an, um das Adobe Commerce-Problem zu beheben, bei dem der langsame Cron-Auftrag „aggregate_sales_report_bestsellers_data“ große Datenbanktabellen „sales_order“ und „sales_order_item“ betrifft.
exl-id: 48e9852d-2cf6-411c-adf6-f91ac7743338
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
source-wordcount: '342'
ht-degree: 0%
---
# ACSD-51857: Langsamer Cron-Vorgang `aggregate_sales_report_bestsellers_data` beeinträchtigt die Leistung

Der Patch „ACSD-51857“ behebt das Problem, dass der langsame Cron-Vorgang `aggregate_sales_report_bestsellers_data` große `sales_order`- und `sales_order_item`-Datenbanktabellen betrifft. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.34 installiert ist. Die Patch-ID ist ACSD-51857. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Cron-Auftragsleistung von `aggregate_sales_report_bestsellers_data` ist in den Datenbanktabellen `sales_order` und `sales_order_item` langsam.

Um dies zu beheben, wurde die Hauptdatenabfrage, die Daten für den Bericht erfasst, in eine effizientere Form umgeschrieben. Jetzt wird eine Unterabfrage verwendet, um eine Teilmenge der Daten zu bestimmen.

Damit die Unterabfrage so schnell wie möglich funktioniert, wurde ein neuer Index für die `sales_order`-Datenbanktabelle hinzugefügt: `SALES_ORDER_STORE_STATE_CREATED` basierend auf `store_id`, `state` und `created_at` Spalten.

<u>Voraussetzungen</u>

Stellen Sie eine große Anzahl von Bestellungen täglich sicher.

<u>Schritte zur Reproduktion</u>

1. Führt den Cron-Vorgang `aggregate_sales_report_bestsellers_data` aus.
1. Überprüfen Sie die Daten, die im Admin-Dashboard unter der Registerkarte **[!UICONTROL Bestsellers]** angezeigt werden sollen.

<u>Erwartete Ergebnisse</u>:

*[!UICONTROL Quantity per source]* darf auf der Registerkarte **[!UICONTROL Configuration]** nicht leer sein.

<u>Tatsächliche Ergebnisse</u>:

*[!UICONTROL Quantity per source]* unter der Registerkarte **[!UICONTROL Configuration]** ist leer.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
