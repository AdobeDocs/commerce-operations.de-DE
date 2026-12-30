---
title: 'ACSD-66889: Fehler bei der Neuindizierung des Bestands in CLI'
description: Wenden Sie den Patch ACSD-66889 an, um das Adobe Commerce-Problem zu beheben, das beim Ausführen des Inventar-Indexers einen Fehler Trigger.
feature: Inventory
role: Admin, Developer
type: Troubleshooting
exl-id: 289bd211-99f5-489e-9005-58c711ef128e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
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
source-wordcount: '233'
ht-degree: 0%
---
# ACSD-66889: Fehler bei der Neuindizierung des Bestands in CLI

Der Patch ACSD-66889 behebt den Fehler, der beim Ausführen des Inventar-Indexers auftritt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 installiert ist. Die Patch-ID ist ACSD-66889.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.5-p13

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Ausführen des Inventarindexers gibt der Prozess eine Warnung aus, dass der Vorgang veraltet ist und aufgrund einer veralteten Zeichenfolgensyntax nicht abgeschlossen werden kann.

<u>Schritte zur Reproduktion</u>:

1. Führen Sie die Inventar-Neuindizierung mithilfe des CLI-Befehls aus:

   ```shell
   php bin/magento indexer:reindex inventory
   ```

<u>Erwartete Ergebnisse</u>:

Die CLI erstellt den Inventar-Indexer erfolgreich neu.

<u>Tatsächliche Ergebnisse</u>:

Die CLI gibt einen Fehler wegen veralteter Funktionalität aus, und die Inventarindizes verbleiben im Status *Neuindizierung erforderlich*:

```shell
Deprecated Functionality: Using ${var} in strings is deprecated, use {$var} instead in /home/vendor/magento/module-elasticsearch-catalog-permissions/Model/Adapter/FieldMapper/Product/FieldProvider/FieldName/Resolver/CategoryPermission.php on line 24
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
