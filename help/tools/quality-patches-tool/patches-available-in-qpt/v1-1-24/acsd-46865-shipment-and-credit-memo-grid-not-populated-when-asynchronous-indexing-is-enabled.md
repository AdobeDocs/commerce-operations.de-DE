---
title: 'ACSD-46865: [!UICONTROL shipment] und [!UICONTROL credit memo] nicht ausgefüllt, wenn [!UICONTROL asynchronous indexing] aktiviert ist'
description: Wenden Sie den Patch „ACSD-46865“ an, um das Adobe Commerce-Problem zu beheben, bei dem die Raster [!UICONTROL shipment] und [!UICONTROL credit memo] nicht ausgefüllt sind, wenn [!UICONTROL asynchronous indexing] aktiviert ist.
feature: Cache, Orders, Returns, Shipping/Delivery
role: Admin
exl-id: 6f84f5b6-6c34-476c-aae5-9a8ba306f8e4
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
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
source-wordcount: '333'
ht-degree: 0%
---
# ACSD-46865: [!UICONTROL shipment] und [!UICONTROL credit memo] nicht ausgefüllt, wenn [!UICONTROL asynchronous indexing] aktiviert ist

Der Patch „ACSD-46865“ behebt das Problem, dass die Raster [!UICONTROL shipment] und [!UICONTROL credit memo] nicht ausgefüllt werden, wenn [!UICONTROL asynchronous indexing] aktiviert ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 installiert ist. Die Patch-ID ist ACSD-46865. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Raster [!UICONTROL Shipment] und [!UICONTROL credit memo] werden nicht ausgefüllt, wenn [!UICONTROL asynchronous indexing] aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie in der [!DNL Commerce]-Admin zu **[!UICONTROL Set Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Advanced]** > **[!UICONTROL Developer]** > **[!UICONTROL Grid Settings]** > **[!UICONTROL Asynchronous indexing Enable]** = *JA*.
2. Wechseln Sie erneut zu **[!UICONTROL Set Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Sales]** > **[!UICONTROL Orders]** > **[!UICONTROL Invoices]** > **[!UICONTROL Shipments]** > **[!UICONTROL Credit Memos Archiving]** > **[!UICONTROL Enable Archiving]** = *[!UICONTROL YES]*.
3. Konfigurationscache leeren.
4. Erteilen Sie eine neue Gastbestellung für ein einfaches Produkt.
5. Cron ausführen.
6. Öffnen Sie die Bestellung im Administrator von [!UICONTROL Commerce], indem Sie zu **[!UICONTROL Sales]** > **[!UICONTROL Orders]** wechseln und eine Rechnung und eine Gutschrift generieren.
7. Bestellung in [!UICONTROL Archive] verschieben.
8. Erstellen Sie eine weitere Bestellung für ein einfaches Produkt.
9. Cron ausführen.
10. Wechseln Sie zur neuen Bestellung und erstellen Sie eine neue Lieferung, eine Rechnung und eine Gutschrift.
11. Cron ausführen.
12. Überprüfen Sie die Raster [!UICONTROL shipments], [!UICONTROL invoices] und [!UICONTROL credit memo] im Administrator-Ordner.

<u>Erwartete Ergebnisse</u>:

Neue [!UICONTROL shipment], [!UICONTROL invoice] und [!UICONTROL credit memo] werden angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Neue [!UICONTROL shipment], [!UICONTROL invoice] und [!UICONTROL credit memo] werden nicht angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
