---
title: 'ACSD-66082: Das Musterbild eines Produkts kann nicht durch einen Produktimport aktualisiert werden'
description: Wenden Sie den Patch ACSD-66082 an, um das Adobe Commerce-Problem zu beheben, bei dem das Hochladen einer CSV-Datei mit dem Feld swatch_image, das auf EMPTY_VALUE zum Aufheben der Einstellung von Farbfeldbildern eingestellt ist, dazu führt, dass der Importvorgang mit einem Fehler fehlschlägt.
feature: Products, Data Import/Export, Media
role: Admin, Developer
type: Troubleshooting
exl-id: 0bfff90e-5f1f-4c87-8a99-efc5bb0d814b
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 0%
---
# ACSD-66082: Das Musterbild eines Produkts kann nicht durch einen Produktimport aktualisiert werden

Mit dem Patch ACSD-66082 wird das Problem behoben, dass es nicht möglich war, das Musterbild eines Produkts durch einen Produktimport zu aktualisieren. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 installiert ist. Die Patch-ID ist ACSD-66082. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das Hochladen einer CSV-Datei mit dem Feld `swatch_image`, das auf `EMPTY_VALUE` gesetzt ist, um die Einstellung von Farbfeldbildern aufzuheben, führt dazu, dass der Importvorgang mit einem Fehler fehlschlägt.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]**. Klicken Sie neben der Schaltfläche **[!UICONTROL Add Product]** auf den Abwärtspfeil und wählen Sie **[!UICONTROL Simple Product]** aus. Legen Sie **[!UICONTROL SKU]** auf *ABC* fest.
1. Laden Sie ein PNG-Bild mit dem Namen *testing.png* in `var/import/images/` hoch.
1. Erstellen Sie eine CSV-Datei mit folgendem Inhalt:

   ```text
   sku,swatch_image,swatch_image_label
   ABC,testing.png,testing
   ```

1. Wechseln Sie zu **[!UICONTROL System]** > **[!UICONTROL Import]**, um die Datei zu importieren, indem Sie die folgenden Einstellungen anpassen:
   * **[!UICONTROL Entity type]**: *Produkte*
   * **[!UICONTROL Import Behavior]**: *Hinzufügen/Aktualisieren*
   * Klicken Sie auf **[!UICONTROL Choose File]**, um die im vorherigen Schritt erstellte CSV-Datei zum Importieren auszuwählen. Der Import ist erfolgreich und das Farbfeld wird hinzugefügt.
1. Aktualisieren Sie die CSV-Datei mit dem folgenden Inhalt:

   ```text
   sku,swatch_image,swatch_image_label
   ABC,__EMPTY__VALUE__,__EMPTY__VALUE__
   ```

1. Wiederholen Sie den Importvorgang.

<u>Erwartete Ergebnisse</u>:

Das Farbfeldbild ist nicht festgelegt.

<u>Tatsächliche Ergebnisse</u>:

Der Importvorgang gibt einen Fehler aus.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
