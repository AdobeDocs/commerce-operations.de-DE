---
title: 'MDVA-40488: Konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten werden nicht in der richtigen Preisspanne angezeigt'
description: Der MDVA-40488 Patch löst das Problem, dass konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten nicht in der richtigen Preisklasse angezeigt werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.9 installiert ist. Die Patch-ID lautet MDVA-40488. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.
feature: Configuration, Orders, Products
role: Admin
exl-id: 9a843d1b-88df-4bd7-a358-3aa34c436bdf
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '571'
ht-degree: 0%
---
# MDVA-40488: Konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten werden nicht in der richtigen Preisspanne angezeigt

Der MDVA-40488 Patch löst das Problem, dass konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten nicht in der richtigen Preisklasse angezeigt werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.9 installiert ist. Die Patch-ID lautet MDVA-40488. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten werden nicht in der richtigen Preisspanne angezeigt.

<u>Voraussetzungen</u>:

Gehen Sie zu Commerce Admin > **Stores** > **Konfiguration** > **Katalog** > **Inventar** > **Lageroptionen** und setzen Sie **Nicht vorrätige Produkte anzeigen**-Konfiguration auf *Ja*.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein konfigurierbares Produkt mit zwei zugehörigen Produkten. Zum Beispiel: einfache Produkte Rot und Braun.
1. Setzen Sie den Bestand des einfachen Produkts auf Rot, und setzen Sie den Lagerstatus auf *Auf Lager*, und setzen Sie dann den Produktstatus aktivieren auf *Nein*.
1. Legen Sie den Bestand des einfachen braunen Produkts fest und setzen Sie dann den Produktstatus aktivieren auf *Ja*.
1. Stellen Sie sicher, dass der konfigurierbare Produktbestandsstatus *Auf Lager* ist.
1. Ändern Sie den Bestand des einfachen braunen Produkts auf 0 und setzen Sie den Lagerstatus auf *Nicht vorrätig*.
1. Zu diesem Zeitpunkt ist der konfigurierbare Produktbestandsstatus noch *Auf Lager*.
1. Neuindizierung durchführen.
1. Überprüfen Sie `min_price` und `max_price` für das konfigurierbare Produkt in der Tabelle `catalog_product_index_price` DB - die beiden Werte sind auf 0 festgelegt.
1. Wenn wir jedoch den konfigurierbaren Produktbestandsstatus auf *Nicht vorrätig* setzen und eine Neuindizierung durchführen, können wir Werte von `min_price` und `max_price` sehen, die nicht gleich null sind.

<u>Erwartete Ergebnisse</u>:

Wenn alle untergeordneten Produkte *nicht vorrätig* sind und das konfigurierbare Produkt selbst ebenfalls *nicht vorrätig* ist, wird der Preis anhand aller untergeordneten Produkte berechnet.

<u>Tatsächliche Ergebnisse</u>:

Die Werte `min_price` und `max_price` für das konfigurierbare Produkt in der Tabelle `catalog_product_index_price` DB werden auf 0 gesetzt, wenn der konfigurierbare Lagerstatus *Auf Lager* ist, aber wenn er *Nicht vorrätig* ist, werden sie zu Werten ungleich null.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
