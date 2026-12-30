---
title: 'ACSD-51431: Indexerstatus ist *[!UICONTROL Working]* auch wenn im Änderungsprotokoll keine Einträge vorhanden sind'
description: Wenden Sie den Patch ACSD-51431 an, um das Adobe Commerce-Problem zu beheben, bei dem der Indexerstatus *[!UICONTROL Working]* ist, obwohl im Änderungsprotokoll keine Einträge vorhanden sind.
feature: Logs, Price Indexer
role: Admin
exl-id: c87c059b-f435-468d-a7fe-e6786fdba1f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 3c398179-d35a-51ba-b317-6c5b95feef5e
    internal-label: Logs
  - id: b0d35b91-b9b0-5983-b37c-f35bd2650b53
    internal-label: Price Indexer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 0%
---
# ACSD-51431: Indexerstatus ist *[!UICONTROL Working]*, obwohl es keine Einträge im Änderungsprotokoll gibt

Mit dem Patch „ACSD-51431“ wird das Leistungsproblem behoben, bei dem der Indexerstatus *[!UICONTROL Working]* lautet, obwohl im Änderungsprotokoll keine Einträge vorhanden sind. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.33 installiert ist. Die Patch-ID ist ACSD-51431. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Indexerstatus ist *[!UICONTROL Working]*, auch wenn im Änderungsprotokoll keine Einträge vorhanden sind.

<u>Schritte zur Reproduktion</u>:

1. **[!UICONTROL indexers]** auf [!UICONTROL Update on Schedule] setzen.
1. Konfigurieren Sie den Cron-Auftrag so, dass er jede Minute ausgeführt wird.
1. Änderungen an verschiedenen Produkten gleichzeitig speichern.
1. `bin/magento indexer:status` in einigen Minuten ausführen.

<u>Erwartete Ergebnisse</u>:

Die Änderungen werden verarbeitet und die Indexer haben den Status *[!UICONTROL Ready]*. Der Status von *[!UICONTROL Schedule]* ist *[!UICONTROL idle (0 in the backlog)]*.

<u>Tatsächliche Ergebnisse</u>:

Die Änderungen werden verarbeitet und die Indexer haben den Status *[!UICONTROL Ready]*. Der Status *[!UICONTROL Schedule]* wird jedoch als *[!UICONTROL working (0 in the backlog)]* angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
