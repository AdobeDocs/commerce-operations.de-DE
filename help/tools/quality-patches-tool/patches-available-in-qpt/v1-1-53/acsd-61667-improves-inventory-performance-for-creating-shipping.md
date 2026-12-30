---
title: 'ACSD-61667: Verbessert die Inventarleistung für die Versanderstellung'
description: Wenden Sie den ACSD-60584 Patch an, um die Inventarleistung für die Versanderstellung zu verbessern, falls viele Quellen mit Abholung im Geschäft vorhanden sind.
feature: Customers, Shipping/Delivery
role: Admin, Developer
exl-id: 47682daf-9117-45f1-ab09-a66c13132ff3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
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
source-wordcount: '311'
ht-degree: 0%
---
# ACSD-61667: Verbessert die Inventarleistung für die Versanderstellung

Mit dem Patch „ACSD-61667“ wird das Problem behoben, dass der Händler die Bestellung nicht versenden kann, wenn der Abholspeicher [[!DNL Inventory Management for Commerce]](https://experienceleague.adobe.com/de/docs/commerce-admin/inventory/introduction) (ehemals MSI) mit mehreren Quellen aktiviert ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.53 installiert ist. Die Patch-ID ist ACSD-61667. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Sie können die Bestellung nicht mit mehreren Quellen versenden, wenn der MSI Pickup Store aktiviert ist. Dieser Patch verbessert die Inventarleistung, um bei vielen Quellen mit Ladenabholung Versandkosten zu erstellen.

<u>Voraussetzungen:</u>:

Adobe Commerce Inventory-Module sind installiert und aktiviert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie über *10* Quellen und aktivieren Sie deren Abholstandorte.
1. Der Pickup Store ist aktiviert unter **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Delivery Methods]** > **[!UICONTROL In-Store Delivery]**.
1. Erstellen Sie eine große Anzahl von Abholaufträgen.
1. Wechseln Sie zu **[!UICONTROL Admin login]** und wählen Sie **[!UICONTROL Sales]** > **[!UICONTROL Orders]** > **[!UICONTROL View]** aus.
1. Filtern und prüfen Sie auf ausstehende Bestellungen.
1. Klicken Sie auf **[!UICONTROL Ship]**.

<u>Erwartete Ergebnisse</u>:

Die Versandseite wird erwartungsgemäß geladen.

<u>Tatsächliche Ergebnisse</u>:

Es wird der Fehler *503 Maximales Ausführungszeitlimit* angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
