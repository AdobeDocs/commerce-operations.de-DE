---
title: 'ACSD-48210: Das Attribut für den spezifischen Bereich der Speicheransicht überschreibt globale Werte'
description: Wenden Sie den Patch ACSD-48210 an, um das Adobe Commerce-Problem zu beheben, ein *[!UICONTROL Website Scope]*-Attribut in einer bestimmten Store-Ansicht zu aktualisieren, und überschreiben Sie die Attributwerte im globalen Bereich.
feature: Products, Attributes
role: Admin, Developer
exl-id: 944089c6-2f05-4c51-86ea-ede124bff80b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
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
source-wordcount: '374'
ht-degree: 0%
---
# ACSD-48210: Store-Ansicht-spezifische Bereichsattribute überschreiben globale Werte

Mit dem Patch „ACSD-48210“ wird das Problem behoben, dass beim Aktualisieren eines *[!UICONTROL Website Scope]*-Attributs in einer bestimmten Store-Ansicht die Attributwerte im globalen Umfang überschrieben werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 installiert ist. Die Patch-ID ist ACSD-48210. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Aktualisieren eines *[!UICONTROL Website Scope]*-Attributs innerhalb einer bestimmten Store-Ansicht überschreiben die Attributwerte im globalen Gültigkeitsbereich.

Der Import von Produktpreisen mit mehreren Zeilen, die dieselben `SKU` und `store_view_code` teilen, führte zu falschen Aktualisierungen der Preise in den Bereichen *[!UICONTROL All Store View]* und *[!UICONTROL Default Store]*. Wenn Sie das Attribut für den Website-Umfang in einer bestimmten Store-Ansicht ändern, wird der Wert des Attributs im globalen Umfang nicht mehr überschrieben.
<u>Schritte zur Reproduktion</u>:

1. *[!UICONTROL Catalog Price Scope]* zu *[!UICONTROL Website]* konfigurieren.
1. Erstellen Sie ein einfaches Produkt mit dem Namen *SP01* und setzen Sie den Preis auf *$84.50*.
1. Importieren Sie das Produkt mit der folgenden CSV-Datei:

   ```text
   sku,store_view_code,price
   SP01,default,99.99
   SP01,default,86.59
   ```

1. Überprüfen Sie den Produktpreis in den Bereichen *[!UICONTROL All Store View]* und *[!UICONTROL Default Store]*.

<u>Erwartete Ergebnisse</u>:

* Der erste nicht leere Wert wird für den Bereich *[!UICONTROL Default Store]* verwendet.
* Der Bereich *[!UICONTROL All Store View]* bleibt unverändert.

<u>Tatsächliche Ergebnisse</u>:

* Der Preis für den *[!UICONTROL All Store View]*-Bereich ändert sich in *$86.59*.
* Der Preis für den *[!UICONTROL Default Store]*-Bereich ändert sich in *$86.59*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
