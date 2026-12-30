---
title: 'ACSD-52287: Status der archivierten Bestellungen ändert sich nicht'
description: Wenden Sie den Patch ACSD-52287 an, um das Adobe Commerce-Problem zu beheben, bei dem sich der Status der archivierten Bestellungen nach der Übermittlung der Gutschrift nicht von „Abgeschlossen“ in „Geschlossen“ im Raster ändert.
feature: Orders, Checkout
role: Admin, Developer
exl-id: 012f49ba-fdc1-4e1e-87fe-7b9c661f231b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '422'
ht-degree: 0%
---
# ACSD-52287: Status der archivierten Bestellungen ändert sich nicht

Mit dem Patch „ACSD-52287“ wird das Problem behoben, dass sich der Status der archivierten Bestellungen nach der Übermittlung der Gutschrift nicht von &quot;*Abgeschlossen*&quot; in &quot;*Geschlossen*&quot; im Raster ändert. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.38 installiert ist. Die Patch-ID ist ACSD-52287. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Status der archivierten Bestellungen ändert sich nach der Übermittlung der Gutschrift nicht von *Abgeschlossen* zu *Geschlossen* im Raster.

<u>Schritte zur Reproduktion</u>:

1. *[!UICONTROL Asynchronous Indexing]* konfigurieren.
   * Navigieren Sie in der Admin-Seitenleiste zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**.
   * Erweitern Sie im linken Bereich den Abschnitt **[!UICONTROL Advanced]** und wählen Sie darunter **[!UICONTROL Developer]**.
   * Erweitern Sie den Abschnitt **[!UICONTROL Grid Settings]**.
   * *[!UICONTROL Asynchronous indexing]* auf *Ja* setzen.
   * Klicken Sie auf **[!UICONTROL Save Config]**.
1. *[!UICONTROL Order Archive]* konfigurieren.
   * Navigieren Sie in der Admin-Seitenleiste zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**.
   * Erweitern Sie im linken Bereich den Abschnitt **[!UICONTROL Sales]** und wählen Sie darunter **[!UICONTROL Sales]**.
   * Erweitern Sie den Abschnitt **[!UICONTROL Orders, Invoices, Shipments, Credit Memos Archiving]**.
   * *[!UICONTROL Enable Archiving]* auf *Ja* festlegen (den Rest der Konfigurationen als Standard beibehalten).
   * Klicken Sie auf **[!UICONTROL Save Config]**.
1. Bestellung im Frontend.
1. Führen Sie [!DNL cron] aus, damit die Reihenfolge in *[!UICONTROL Admin Order Grid]* angezeigt wird.
1. Um den Bestellstatus auf *Abgeschlossen* zu aktualisieren, stellen Sie die Rechnung und den Versand aus.
1. Führen Sie [!DNL cron] aus, um *[!UICONTROL Sales Order Grid]* mit dem neuesten Bestellstatus zu aktualisieren.
1. Archivieren Sie die Bestellung.
1. Navigieren Sie zu *[!UICONTROL Archived order grid]*.
1. Öffnen Sie die archivierte Bestellung und erstatten Sie die Bestellung offline, indem Sie eine [!UICONTROL Credit Memo] erstellen, um [!UICONTROL Order status]: *Geschlossen* zu machen.
1. Führen Sie [!DNL cron] einige Male aus.
1. Überprüfen Sie *[!UICONTROL Archived order grid]* auf den Status der neuen Bestellung.

<u>Erwartete Ergebnisse</u>:

Die Bestellung wird als *Geschlossen* angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Die Bestellung wird als *Abgeschlossen* angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
