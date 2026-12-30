---
title: 'ACSD-63572: Temporäre Indexertabellen „catalogrule“ werden nicht bereinigt, wenn der Indexerprozess beendet wird'
description: Wenden Sie den Patch ACSD-63572 an, um das Adobe Commerce-Problem zu beheben, bei dem die Indexertabellen nicht bereinigt werden, wenn der Prozess aufgrund eines System-Upgrades oder -Stopps in [!UICONTROL CLI] beendet wurde.
feature: System
Role: Admin, Developers
exl-id: 1cab7058-ca20-4d43-bfca-9b0e3ad35f42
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
source-wordcount: '301'
ht-degree: 0%
---
# ACSD-63572: `catalogrule` temporäre Indexertabellen werden nicht bereinigt, wenn der Indexerprozess beendet wird

Mit dem Patch „ACSD-63572“ wird das Problem behoben, dass die temporären Indexertabellen nicht bereinigt werden, wenn der Prozess aufgrund eines System/Upgrades oder Anhaltens in [!UICONTROL CLI] beendet wurde. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-63572. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Temporäre Indexertabellen werden nicht bereinigt, wenn der Prozess aufgrund eines System-Upgrades oder Anhaltens in [!UICONTROL CLI] beendet wurde.

<u>Schritte zur Reproduktion</u>:

1. [!UICONTROL CLI] öffnen.
1. Befehl ausführen: `bin/magento indexer:reindex catalogrule_rule`.
1. Vorgang abbrechen, bevor er abgeschlossen ist mit: `^C`.
1. Indexer zurücksetzen mit: `bin/magento indexer:reset catalogrule_rule catalogrule_product`.
1. Wiederholen Sie die vorherigen Schritte mehrmals.
1. Suchen Sie nach den folgenden temporären Tabellen, die in der Datenbank erstellt wurden:

   ```text
   catalogrule_product__temp*
   catalogrule_product_price__temp*
   ```

<u>Erwartete Ergebnisse</u>:

Die alten temporären Tabellen werden gelöscht, wenn sie nicht benötigt werden.

<u>Tatsächliche Ergebnisse</u>:

Die alten temporären Tabellen werden nicht entfernt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
