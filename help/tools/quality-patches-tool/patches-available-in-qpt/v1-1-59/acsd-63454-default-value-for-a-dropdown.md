---
title: 'ACSD-63454: Standardwert für ein Dropdown-Menü und Attribute mit Mehrfachauswahl werden nicht ordnungsgemäß in der Datenbank gespeichert'
description: Wenden Sie den Patch ACSD-63454 an, um das Adobe Commerce-Problem zu beheben, bei dem der Standardwert für ein Dropdown-Menü und mehrere Select-Attribute nicht ordnungsgemäß in der Datenbank gespeichert werden.
feature: Attributes, Products
role: Admin, Developer
exl-id: fa79a3bb-e615-44cb-8d84-da892f924fd0
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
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
source-wordcount: '371'
ht-degree: 2%
---
# ACSD-63454: Standardwert für die Attribute [!UICONTROL Dropdown] und [!UICONTROL Multiple Select] wird nicht ordnungsgemäß in der Datenbank gespeichert

Der Patch „ACSD-63454“ behebt das Problem, dass der Standardwert für die Attribute [!UICONTROL Dropdown] und [!UICONTROL Multiple Select] nicht ordnungsgemäß in der Datenbank gespeichert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 installiert ist. Die Patch-ID ist ACSD-63454. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Standardwert für die Attribute [!UICONTROL Dropdown] und [!UICONTROL Multiple Select] wird nicht korrekt in der Datenbank gespeichert. Anstatt den Standardwert zu aktualisieren, wird der neue Wert durch ein Komma getrennt an den alten Wert angehängt.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich beim Backend an und gehen Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Attributes]* > **[!UICONTROL Product]**.
1. Klicken Sie auf **[!UICONTROL Add New Attribute]**.
1. Legen Sie auf der Registerkarte **[!UICONTROL Properties]** Folgendes fest:
   * **[!UICONTROL Default Label]**: *Test*
   * **[!UICONTROL Catalog Input Type for Store Owner]**: *[!UICONTROL Multiple Select]*
   * **[!UICONTROL Manage Options]**: Fügen Sie zwei Optionen hinzu, ohne **[!UICONTROL Is Default]** auszuwählen.
1. Klicken Sie auf **[!UICONTROL Save Attribute]**.
1. Überprüfen Sie in der Datenbank, ob die Spalte `default_value` leer ist.

   `select attribute_code, default_value from eav_attribute where attribute_code = 'test';`

1. Gehen Sie zurück und legen Sie eine der beiden Optionen als **[!UICONTROL Is Default]** fest.
1. Überprüfen Sie erneut die Datenbank, um sicherzustellen, dass `default_value` jetzt die ausgewählte Option-ID enthält.
1. Gehen Sie zurück und ändern Sie die Standardoption, indem Sie die andere Option auswählen.

<u>Erwartete Ergebnisse</u>:

Der neue Standardwert sollte den alten Wert in der Datenbank ersetzen.

<u>Tatsächliche Ergebnisse</u>:

Anstatt den Standardwert durch den neuen zu ersetzen, fügt es den neuen Wert durch ein Komma getrennt an den alten Wert an.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
