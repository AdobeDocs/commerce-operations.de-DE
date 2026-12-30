---
title: 'ACP2E-3705: Die Cron-Ausführung von „indexer_update_all_views“ schlägt fehl, wenn „MAGE_INDEXER_THREADS_COUNT“ festgelegt ist'
description: Wenden Sie den ACP2E-3705-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die Cron-Ausführung von „indexer_update_all_views“ fehlschlägt, wenn „MAGE_INDEXER_THREADS_COUNT“ festgelegt ist.
feature: Catalog Management, B2B
role: Admin, Developer
exl-id: 111325fa-8ed5-45f9-9e68-b52f4425d253
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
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
source-wordcount: '282'
ht-degree: 0%
---
# ACP2E-3705: `indexer_update_all_views` Cron-Ausführung schlägt fehl, wenn `MAGE_INDEXER_THREADS_COUNT` festgelegt ist

>[!NOTE]
>
>Dieser Patch ersetzt das [ACSD-64112](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-59/acsd-64112-indexer-update-all-views-cron-execution-fails.md) für die Versionen 2.4.7 und höher.

Mit dem Patch ACP2E-3705 wird das Problem behoben, dass die Ausführung von `indexer_update_all_views` Cron fehlschlägt, wenn `MAGE_INDEXER_THREADS_COUNT` festgelegt ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.61 installiert ist. Die Patch-ID lautet ACP2E-3705. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die `indexer_update_all_views` Cron-Ausführung schlägt fehl, wenn `MAGE_INDEXER_THREADS_COUNT` auf einen Wert größer als *2* eingestellt ist, was sich speziell auf den [!UICONTROL Customer Segments]-Indexer mit aktiviertem B2B auswirkt.

<u>Schritte zur Reproduktion</u>:

1. QPT-Patch anwenden [ACSD-64112](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-59/acsd-64112-indexer-update-all-views-cron-execution-fails.md).
1. Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Category permissions]**.
1. **[!UICONTROL Category Permissions]** aktivieren.
1. Setzen Sie die folgenden Indexer auf den Modus **[!UICONTROL Update on Schedule]**:

   ```shell
   bin/magento indexer:set-mode schedule catalogpermissions_category catalogpermissions_product
   ```

1. Erstellen Sie einige Produkte und weisen Sie sie einer Kategorie zu.
1. Führt eine vollständige Neuindizierung durch.
1. Zu einer Kategorie gehen und **[!UICONTROL Category Permissions]** festlegen.
1. `indexer_update_all_views` Cron-Auftrag ausführen, bei dem `MAGE_INDEXER_THREADS_COUNT` auf *8* gesetzt ist.

<u>Erwartete Ergebnisse</u>:

Die Neuindizierung wird fehlerfrei abgeschlossen.

<u>Tatsächliche Ergebnisse</u>:

Beim Cron-Vorgang `indexer_update_all_views` tritt der folgende Fehler auf:

```text
Magento\Framework\DB\Adapter\TableNotFoundException: SQLSTATE[42S02]: Base table or view not found: 1146 Table 'magento.catalogpermissions_category_cl__tmp67acb6582cec12_69065236' doesn't exist, query was: SELECT MAX(id) as max, COUNT(*) as cnt FROM (SELECT `catalogpermissions_category_cl__tmp67acb6582cec12_69065236`.* FROM
```


## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: Upgrades und Patches > Anwenden von Patches im Handbuch zu Commerce in Cloud-Infrastruktur .

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
* [Neuindizierung im Parallelmodus](/help/configuration/cli/manage-indexers.md#reindexing-in-parallel-mode) im Commerce-Konfigurationshandbuch.
