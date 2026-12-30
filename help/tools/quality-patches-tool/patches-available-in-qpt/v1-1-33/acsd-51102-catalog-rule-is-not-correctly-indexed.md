---
title: 'ACSD-51102: Katalogregel wird auf eine große Anzahl von Produkten angewendet, die nicht korrekt indiziert sind'
description: Wenden Sie den ACSD-51102-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem eine Katalogregel, die auf eine große Anzahl von Produkten angewendet wird, nicht korrekt indiziert wird, wenn die Regel durch ein geplantes Update aktiviert wird.
feature: Catalog Management, Products
role: Admin
exl-id: 35a8078d-667b-4101-8562-ece052b44c9c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '436'
ht-degree: 0%
---
# ACSD-51102: Katalogregel wird auf eine große Anzahl von Produkten angewendet, die nicht korrekt indiziert sind

Mit dem Patch ACSD-51102 wird das Problem behoben, dass eine Katalogregel, die auf eine große Anzahl von Produkten angewendet wird, nicht korrekt indiziert wird, wenn die Regel durch eine geplante Aktualisierung aktiviert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 installiert ist. Die Patch-ID ist ACSD-51102. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Eine Katalogregel, die auf eine große Anzahl von Produkten angewendet wird, wird nicht korrekt indiziert, wenn die Regel durch eine geplante Aktualisierung aktiviert wird.

Voraussetzungen:

* Cron-Auftrag wird jede Minute eingerichtet und ausgeführt.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen großen Katalog mit Tausenden von Produkten, um die Laufzeit der *Katalogregel* Indexer von mehr als 120 Sekunden zu erreichen, wenn Katalogregeln aktiviert sind.
2. Erstellen Sie zwei Katalogregeln mit dem Status *Aktiv*, der auf *Nein* gesetzt ist.  Beispiel: *Test 1* und *Test 2*. Jede Regel sollte sich auf alle Produkte im Katalog auswirken und dazu führen, dass der Indexer länger als 120 Sekunden ausgeführt wird.
3. Stellen Sie sicher, dass der Status des Indexers *Bereit* lautet.
4. Erstellen Sie geplante Aktualisierungen, um diese beiden Regeln zu aktivieren. *Der Zeitplan für den Test 2* sollte kurz nach dem *Test 1* beginnen. Beispielsweise mit einem Unterschied von 1 Minute.
5. Überprüfen Sie die Produktpreise auf der Storefront.

<u>Erwartete Ergebnisse</u>

Es werden Rabatte von beiden Regeln angewendet.

<u>Tatsächliche Ergebnisse</u>

Es wird nur der erste Regelrabatt angewendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
