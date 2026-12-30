---
title: 'ACSD-62577: Leistungsoptimierung der Storefront-Suche'
description: Wenden Sie den Patch ACSD-62577 an, um das Adobe Commerce-Problem zu beheben, bei dem die Storefront-Suchleistung aufgrund der langsamen Abfrageausführung beeinträchtigt wird, die durch eine große Tabelle „search_query“ verursacht wird.
feature: Search
role: Admin, Developer
exl-id: 211c1e3c-0739-4ff6-a25c-b27d335920d1
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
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
source-wordcount: '325'
ht-degree: 0%
---
# ACSD-62577: Leistungsoptimierung der Storefront-Suche

Der Patch ACSD-62577 behebt das Problem der langsamen Leistung von Storefront-Suchanfragen, indem sowohl Abfrage- als auch Tabellenindizes optimiert werden. Dieser Patch ist ab dem [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 verfügbar. Die Patch-ID ist ACSD-62577. Das Problem wurde planmäßig in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6, 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Große `search_query` Tabellen verlangsamen die Storefront-Suche erheblich und erhöhen die Frontend-Antwortzeiten aufgrund ineffizienter Abfragen und fehlender optimierter Tabellenindizes.

<u>Schritte zur Reproduktion</u>:

1. Richten Sie Adobe Commerce Developer mithilfe des Leistungs-Toolkits `small.xml` ein.
1. Greifen Sie auf die SQL-Befehlszeile zu und löschen Sie die Tabelle `search_query` mithilfe der folgenden Befehle:

   ```text
   SET FOREIGN_KEY_CHECKS = 0;  
   DROP TABLE search_query;  
   SET FOREIGN_KEY_CHECKS = 1;  
   ```

1. Füllen Sie die Tabelle `search_query` mit einer großen Anzahl von Datensätzen, z. B. 4 Millionen Datensätze.
1. Neuindizierung von Triggern und Leeren von Caches.

   ```shell
   bin/magento indexer:reindex  
   bin/magento c:c  
   bin/magento c:f  
   ```

1. Debug-Protokolle für die Datenbank aktivieren:

   ```shell
   bin/magento dev:query-log:enable  
   ```

1. Suchen Sie einen Begriff in der Suchleiste der Storefront, z. B.
   `http://your_magento_instance/default/catalogsearch/result/?q=test.`
1. Überprüfen Sie `db.log` für die Ausführungszeit der Abfrage für die folgende SQL:

   ```sql
   SELECT COUNT(*) FROM (  
   SELECT DISTINCT `main_table`.`query_text`  
   FROM `search_query` AS `main_table`  
   WHERE (main_table.store_id IN (1))  
   AND (main_table.num_results > 0)  
   ORDER BY `main_table`.`popularity` DESC  
   LIMIT 100  ) AS `result` WHERE (result.query_text = 'test')  
   ```

<u>Erwartete Ergebnisse</u>:

Die Abfrageausführungszeit wird optimiert, was zu einer weniger signifikanten Verlängerung der Antwortzeit bei der Verarbeitung großer `search_query` Tabellen führt.

<u>Tatsächliche Ergebnisse</u>:

Die Ausführungszeit der Abfrage nimmt aufgrund der ineffizienten Verarbeitung der großen `search_query`-Tabelle erheblich zu:

```text
TIME: 10.8520 seconds  
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
