---
title: 'ACSD-59083: Fehler bei Basistabelle oder Ansicht nicht gefunden bei gleichzeitigen Aktualisierungen der Ansicht'
description: Wenden Sie den ACSD-59083-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem bestimmte Datenbankaktualisierungsvorgänge mit dem Fehler „Basistabelle oder Ansicht nicht gefunden“ fehlschlagen.
feature: System
role: Admin, Developer
exl-id: a0fa2ac9-e61f-43d5-81ff-edf178b1abc0
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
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
source-wordcount: '298'
ht-degree: 0%
---
# ACSD-59083: *Basistabelle oder Ansicht nicht gefunden* Fehler bei gleichzeitigen `mview` Aktualisierungen

Der Patch „ACSD-59083“ behebt das Problem, dass bestimmte Datenbankaktualisierungsvorgänge mit dem Fehler „Basistabelle oder Ansicht nicht gefunden“ fehlschlagen, wenn `mview` Aktualisierungen gleichzeitig ausgeführt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 installiert ist. Die Patch-ID ist ACSD-59083. Beachten Sie, dass das Problem in Adobe Commerce 2.4.8 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p5

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Bestimmte Datenbankaktualisierungsvorgänge führen zu Fehlern der Art „Basistabelle oder Ansicht nicht gefunden“, wenn `mview` Aktualisierungen gleichzeitig ausgeführt werden.

<u>Schritte zur Reproduktion</u>:

1. Indexermodus auf **[!UICONTROL Update on Schedule]** festlegen.
1. Fügen Sie Datensätze mithilfe der folgenden SQL-Befehle in `cl` Tabellen ein:

   ```sql
   INSERT INTO catalogrule_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalogrule_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalogsearch_fulltext_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_category_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_attribute_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_category_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_price_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO customer_dummy_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO design_config_dummy_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO salesrule_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO targetrule_product_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO targetrule_rule_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   ```

1. Installieren Sie das Profil `setup/performance-toolkit/profiles/ce/small.xml`.
1. Fügen Sie in der Datei `magento2ee/lib/internal/Magento/Framework/ForeignKey/Config/DbReader.php` in Zeile 72 einen Haltepunkt hinzu.
1. Löschen Sie den Cache.
1. Auf ein beliebiges Produkt klicken **[!UICONTROL Add to Cart]**.
1. Starten Sie den Cron-Vorgang, wenn die Ausführung den Breakpoint erreicht.
1. Setzen Sie den Prozess nach dem Starten des Cron-Auftrags fort.

<u>Erwartete Ergebnisse</u>:

Die Datenbankvorgänge werden ohne Fehler erfolgreich ausgeführt.

<u>Tatsächliche Ergebnisse</u>:

Bei der Ausführung tritt ein Fehler auf:

```text
SQLSTATE[42S02]: Base table or view not found: 1146 Table 'magento24.design_config_dummy_cl__tmp663bb682960345_17794892' doesn't exist in /www/magento24/lib/internal/Magento/Framework/DB/Statement/Pdo/Mysql.php:90
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
