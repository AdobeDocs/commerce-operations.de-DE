---
title: 'ACP2E-3731: Produktexporte mit [!UICONTROL Catalog, Search] Sichtbarkeit schließen Datensätze aus anderen Store-Ansichten ein'
description: Wenden Sie den Patch ACP2E-3731 an, um das Adobe Commerce zu beheben, bei dem Produktexporte mit dem Sichtbarkeitsfilter [!UICONTROL Catalog, Search] aufgrund von Attributvariationen im Store falsche Zeilen in Multi-Store-Setups enthalten.
feature: Data Import/Export
role: Admin, Developer
type: Troubleshooting
exl-id: e363e63c-26fb-43eb-86f7-30057f7d9897
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
source-wordcount: '393'
ht-degree: 0%
---
# ACP2E-3731: Produktexporte mit [!UICONTROL Catalog, Search] Sichtbarkeit schließen Datensätze aus anderen Store-Ansichten ein

Der Patch ACP2E-3731 behebt das Problem, dass Produktexporte mit *[!UICONTROL Catalog, Search]* Sichtbarkeit fälschlicherweise Datensätze aus anderen Store-Ansichten in Multi-Store-Umgebungen enthalten. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID lautet ACP2E-3731. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p9

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Produktexporte enthalten falsche Zeilen, wenn der Sichtbarkeitsfilter in Setups mit mehreren Stores auf *[!UICONTROL Catalog, Search]* festgelegt ist, da die Attributvarianten für den Store gelten.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie im Admin-Bedienfeld zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL All Stores]**, um eine zusätzliche Website-, Store- und Store-Ansicht zu erstellen.
1. Navigieren Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Attributes]* **[!UICONTROL Attribute Set]**. Klicken Sie auf **[!UICONTROL Add Attribute Set]**, um ein Attribut zu erstellen. **[!UICONTROL Based On]** auf *Standard* festlegen.
1. Erstellen Sie ein Produkt und weisen Sie es sowohl der Haupt- als auch der sekundären Website zu.
1. Legen Sie einen Textwert für das neu erstellte Attribut fest, wobei **[!UICONTROL Scope]** auf *Alle Store-Ansichten* gesetzt ist.
1. Ändern Sie den Bereich in die Ansicht des sekundären Speichers und aktualisieren Sie das Attribut mit einem anderen Wert.
1. Ändern Sie den Bereich in die standardmäßige Store-Ansicht und die sekundäre Store-Ansicht und legen Sie dann die Sichtbarkeit des Produkts auf *Individuell nicht sichtbar* fest.
1. Wechseln Sie zu **[!UICONTROL System]** > **[!UICONTROL Export]** und wählen Sie *Produkte* aus dem Dropdown-Menü aus.
1. Legen Sie einen Filter fest, bei dem **[!UICONTROL Visibility]** = *[!UICONTROL Catalog, Search]*, und klicken Sie auf **[!UICONTROL Continue]**.
1. Führen Sie den folgenden Befehl aus, um den Export zu verarbeiten:

   ```shell
   php bin/magento queue:consumers:start exportProcessor
   ```

1. Überprüfen Sie die exportierte Datei.

<u>Erwartete Ergebnisse</u>:

Nur die gefilterten Datensätze werden exportiert.

<u>Tatsächliche Ergebnisse</u>:

Die exportierte Datei enthält eine Zeile für die sekundäre Speicheransicht, die nicht den beim Export festgelegten Filterkriterien entspricht.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
