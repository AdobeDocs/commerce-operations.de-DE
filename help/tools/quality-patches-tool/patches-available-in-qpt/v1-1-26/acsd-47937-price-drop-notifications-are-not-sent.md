---
title: 'ACSD-47937: Preisabfallbenachrichtigungen werden aufgrund von Caching auf Anwendungsebene nicht gesendet'
description: Wenden Sie den Patch ACSD-47937 an, um das Adobe Commerce-Problem zu beheben, bei dem aufgrund des Caching auf Anwendungsebene nicht immer Preisabfallbenachrichtigungen gesendet werden.
feature: Admin Workspace, Cache, Orders
role: Admin
exl-id: 91d8e677-c2bb-4230-bbe3-a2c5f9b82e16
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 0%
---
# ACSD-47937: Preisabfallbenachrichtigungen werden aufgrund von Caching auf Anwendungsebene nicht gesendet

Mit dem Patch ACSD-47937 wird das Problem behoben, dass aufgrund der Zwischenspeicherung auf Anwendungsebene nicht immer Preisabfallbenachrichtigungen gesendet werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.26 installiert ist. Die Patch-ID ist ACSD-47937. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 und 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4, 2.4.5 und 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Kunden erhalten keine E-Mail zu Produktpreisrückgängen für nachfolgende Produktpreisänderungen.

<u>Schritte zur Reproduktion</u>:

1. Aktivieren Sie **[!UICONTROL Product Alert]** für *[!UICONTROL Price Changes]* und *[!UICONTROL Back in Stock]* in **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Product Alert]**.
1. **[!UICONTROL Display Out of Stock Products]** aktivieren.
1. Einfaches Produkt (ABC) mit Menge = 0 erstellen.
1. Erstellen Sie eine Kundin oder einen Kunden aus der Storefront und abonnieren Sie das obige Produkt, um Produktbenachrichtigungen für Preisrückgänge zu erhalten.
1. Starten Sie den Warnhinweis für Kunden.

   ```PHP
   bin/magento queue:consumers:start product_alert
   ```

1. Senken Sie den Preis für das ABC-Produkt.
1. Trigger des Warnhinweiscron des Produkts.

   ```PHP
   php n98-magerun2.phar sys:cron:run catalog_product_alert
   ```

1. Senken Sie den Preis für das ABC-Produkt erneut.
1. Trigger des Warnhinweiscron des Produkts.

   ```PHP
   php n98-magerun2.phar sys:cron:run catalog_product_alert
   ```

>[!NOTE]
>
>Wenn Sie mit dem Tool [!DNL n98] nicht vertraut sind, können Sie `bin/magento cron:run command` wie gewohnt ausführen und die Tabelle `cron_schedule` überwachen, um sicherzustellen, dass der Auftrag `catalog_product_alert` den Status „Erfolg“ erhält.

<u>Erwartete Ergebnisse</u>:

Die zweite Preis-Dropdown-E-Mail wird gesendet.

<u>Tatsächliche Ergebnisse</u>:

Die zweite Preis-Dropdown-E-Mail wird nicht gesendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur

## Verwandtes Lesen

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im Handbuch [!UICONTROL Quality Patches Tool], ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.
* [Best Practices für das Ändern von Datenbanktabellen](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) im Playbook für die Commerce-Implementierung


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
