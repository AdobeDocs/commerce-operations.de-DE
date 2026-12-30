---
title: 'ACSD-63323: Löst die Funktion [!UICONTROL Select All] auf und verbessert die Paginierung und Anzahl der Einträge im Produktkategorien-Popup'
description: Wenden Sie den ACSD-63323-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die Option [!UICONTROL Select All] nicht funktioniert, wenn Produkte zu einer Kategorie hinzugefügt werden. Darüber hinaus wird sichergestellt, dass die Paginierung und die Beschriftung der Datensatzanzahl korrekt funktionieren, wenn Produkte über das Popup-Raster zu einer Kategorie hinzugefügt werden.
feature: Products
role: Admin, Developer
exl-id: 96e318fd-f1dd-4b15-b171-78ae1c8e4e0d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '348'
ht-degree: 0%
---
# ACSD-63323: Löst die Funktion [!UICONTROL Select All] auf und verbessert die Paginierung und Anzahl der Einträge im Produktkategorien-Popup

Mit dem Patch „ACSD-63323“ wird das Problem behoben, dass die Option **[!UICONTROL Select All]** beim Hinzufügen von Produkten zu einer Kategorie nicht funktioniert. Darüber hinaus wird sichergestellt, dass die Paginierung und die Beschriftung der Datensatzanzahl korrekt funktionieren, wenn Produkte über das Popup-Raster zu einer Kategorie hinzugefügt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.60 installiert ist. Die Patch-ID ist ACSD-63323. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Es wurde ein Problem behoben, bei dem die Option **[!UICONTROL Select All]** in Admin > **[!UICONTROL Categories]** > Kategorie auswählen > **[!UICONTROL Products in Category]** > **[!UICONTROL Add Products]** nicht funktioniert. Dies hilft auch bei der Paginierung und der ordnungsgemäßen Funktionsweise des Titels „Anzahl der Einträge“, wenn Produkte über das Popup-Raster zu einer Kategorie hinzugefügt werden.


<u>Schritte zur Reproduktion</u>:

1. Generieren von *1200* Produkten mit dem Befehl:

   ```shell
   bin/magento setup:perf:generate-fixtures ./setup/performance-toolkit/profiles/ce/small.xml
   ```

1. Öffnen Sie **[!UICONTROL Catalog]** > **[!UICONTROL Products]** und sehen Sie sich die Anzahl der Produkte an: *1200* Datensätze gefunden.
1. Standardkategorie > **[!UICONTROL Products in Category]** > **[!UICONTROL Add Products]** öffnen.
1. Klicken Sie auf **[!UICONTROL Assign]** > **[!UICONTROL Select All]**.
1. Ändern Sie die Anzahl der Produkte auf der Seite in einen Wert = *5*.


**Erwartete Ergebnisse**:

*Die Nachricht sollte lauten: 1200 Datensätze gefunden (1200 ausgewählt)*

**Tatsächliche Ergebnisse**:

* Paginierung funktioniert nicht.
* Die falsche Meldung wird angezeigt: *5* Einträge gefunden (*20* ausgewählt)

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
