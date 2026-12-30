---
title: 'ACSD-65787: SchemaBuilder stürzt bei der Schemaerstellung oder -aktualisierung aufgrund des nicht definierten Array-Schlüssels „column“ in den Tabellendaten ab'
description: Wenden Sie den Patch ACSD-65787 an, um das Adobe Commerce-Problem zu beheben, bei dem die SchemaBuilder-Klasse bei der Schemaerstellung oder bei Aktualisierungen aufgrund einer nicht definierten Array-Schlüsselspalte bei der Verarbeitung von Tabellendaten abstürzt.
feature: Backend Development, Deploy
role: Admin, Developer
exl-id: c01d1799-13fe-4657-a480-698efbe45a30
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '262'
ht-degree: 0%
---
# ACSD-65787: `SchemaBuilder` stürzt bei der Schemaerstellung oder -aktualisierung aufgrund des nicht definierten Array-Schlüssels „column“ in den Tabellendaten ab

Der Patch ACSD-65787 behebt das Problem, dass die Klasse `SchemaBuilder` bei der Schemaerstellung oder bei Aktualisierungen aufgrund einer nicht definierten Array-Schlüssel-Spalte bei der Verarbeitung von Tabellendaten abstürzt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 installiert ist. Die Patch-ID ist ACSD-65787. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Klasse `SchemaBuilder` stürzt bei der Schemaerstellung ab oder wird aufgrund einer „Spalte“ des nicht definierten Array-Schlüssels bei der Verarbeitung von Tabellendaten aktualisiert.

<u>Schritte zur Reproduktion</u>:

1. Führen Sie den folgenden Befehl aus:

```shell
bin/magento setup:upgrade
```

<u>Erwartete Ergebnisse</u>:

Keine Fehler.

<u>Tatsächliche Ergebnisse</u>:

```text
Error "Warning: Undefined array key "column" in SchemaBuilder.php on line 90
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
