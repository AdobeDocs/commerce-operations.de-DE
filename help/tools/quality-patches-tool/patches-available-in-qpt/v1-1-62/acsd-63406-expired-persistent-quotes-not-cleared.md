---
title: 'ACSD-63406: Abgelaufene persistente Anführungszeichen werden nicht gelöscht, wenn der Cron-Auftrag persistent_clear_expired ausgeführt wird'
description: Wenden Sie den Patch ACSD-63406 an, um das Adobe Commerce-Problem zu beheben, bei dem die abgelaufenen persistenten Anführungszeichen nicht von einem Cron-Auftrag gelöscht werden, wenn der Cron-Auftrag „persistent_clear_expired“ ausgeführt wird.
feature: Quotes, Shopping Cart
role: Admin, Developer
exl-id: 795d1ddf-0d5b-406c-870b-36cb92cf07fa
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '314'
ht-degree: 0%
---
# ACSD-63406: Abgelaufene persistente Anführungszeichen werden bei Ausführung des Cron-Auftrags `persistent_clear_expired` nicht gelöscht

Der Patch ACSD-63406 behebt das Problem, dass die abgelaufenen persistenten Anführungszeichen von keinem Cron-Auftrag gelöscht werden, wenn der Cron-Auftrag `persistent_clear_expired` ausgeführt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.62 installiert ist. Die Patch-ID ist ACSD-63406. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p9 - 2.4.4-p12, 2.4.5-p8 - 2.4.5-p11, 2.4.6-p6 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Abgelaufene persistente Anführungszeichen werden von keinem Cron-Auftrag gelöscht, wenn der `persistent_clear_expired` Cron-Auftrag ausgeführt wird.

<u>Schritte zur Reproduktion</u>:

1. Kategorie und Produkt erstellen.
1. Wechseln Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Persistent Shopping Cart]**.
   1. Alle Optionen auf *Ja* setzen.
   1. **[!UICONTROL Persistence Lifetime (seconds)]** auf *60* setzen.
1. Kundenkonto in der Storefront erstellen und sich anmelden.
1. Fügen Sie ein Produkt zum Warenkorb hinzu.
1. Melden Sie sich ab, warten Sie 60 Sekunden und melden Sie sich erneut an.

<u>Erwartete Ergebnisse</u>:

Der Cron-Auftrag `persistent_clear_expired` sollte persistente Anführungszeichen basierend auf den Einstellungen für die Persistenzlebensdauer in der Konfiguration löschen.

<u>Tatsächliche Ergebnisse</u>:

Der Wert `is_persistent` für das Kundenangebot bleibt *1* in der Angebotstabelle.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
