---
title: 'ACSD-46938: Leistungsprobleme mit DB-Triggern während „setup:upgrade“'
description: Wenden Sie den Patch ACSD-46938 an, um das Adobe Commerce-Problem zu beheben, bei dem der Befehl „setup:upgrade“ den Indexermodus von „schedule“ in „save“ ändert, was zu erheblichen Leistungseinbußen führt.
feature: Upgrade
role: Admin, Developer
exl-id: a4e88329-c5bb-4666-8738-b78b86056b71
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a8ae7a5a-6cdc-5922-bd0d-6feb44b04984
    internal-label: Upgrade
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
source-wordcount: '315'
ht-degree: 0%
---
# ACSD-46938: Leistungsprobleme mit DB-Triggern während `setup:upgrade`

Mit dem Patch „ACSD-46938“ wird das Problem behoben, dass der Befehl `setup:upgrade` den Indexermodus von „Zeitplan“ in „Speichern“ ändert, was zu erheblichen Leistungseinbußen führt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 installiert ist. Die Patch-ID ist ACSD-46938. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.5-p9

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Leistungsbeeinträchtigung während der Neuerstellung des DB-Triggers in `setup:upgrade`.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen großen Katalog mit vielen Produkten und Kategorien.
1. Melden Sie sich bei [!UICONTROL Admin] an.
1. Setzen Sie alle Indexer auf den Modus [!UICONTROL Update By Schedule].
1. Öffnen Sie ein beliebiges Produkt.
1. Aktualisieren Sie sie. Weisen Sie ihm beispielsweise eine neue Kategorie zu.
1. Klicken Sie auf [!UICONTROL Save].
1. `bin/magento setup:upgrade`- und `bin/magento cron:run`-Befehle parallel ausführen.

<u>Erwartete Ergebnisse</u>:

Die Ausführungszeit des Befehls `bin/magento setup:upgrade` erhöht sich erheblich, wenn der Befehl `bin/magento cron:run` gleichzeitig ausgeführt wird.

<u>Tatsächliche Ergebnisse</u>:

Die Ausführungszeit des Befehls erhöht sich nicht.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
