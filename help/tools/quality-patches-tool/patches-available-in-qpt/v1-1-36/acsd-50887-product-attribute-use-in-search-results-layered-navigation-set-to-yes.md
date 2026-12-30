---
title: 'ACSD-50887: *[!UICONTROL Use in Search Results Layered Navigation]* ohne die Option *[!UICONTROL Use in Search]* auf Ja gesetzt'
description: Wenden Sie den Patch ACSD-50887 an, um das Adobe Commerce-Problem zu beheben, bei dem die Produktattribut-Eigenschaft *[!UICONTROL Use in Search Results Layered Navigation]* auf *Ja* festgelegt werden kann, ohne dass die Option *[!UICONTROL Use in Search]* auch auf *Ja* festgelegt wird.
feature: Attributes, Products, Search, Storefront
role: Admin, Developer
exl-id: 5e797121-c386-4aca-9139-0a02a60be38a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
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
source-wordcount: '402'
ht-degree: 0%
---
# ACSD-50887: *[!UICONTROL Use in Search Results Layered Navigation]* ohne die Option *[!UICONTROL Use in Search]* auf *Ja* gesetzt

Mit dem Patch „ACSD-50887“ wird das Problem behoben, dass die Produktattribut-Eigenschaft *[!UICONTROL Use in Search Results Layered Navigation]* auf *Ja* festgelegt werden kann, ohne dass die Option *[!UICONTROL Use in Search]* auch auf *Ja* festgelegt wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.36 installiert ist. Die Patch-ID ist ACSD-50887. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Produktattribut-Eigenschaft *[!UICONTROL Use in Search Results Layered Navigation]* kann auf *Ja* festgelegt werden, ohne dass die Option *[!UICONTROL Use in Search]* auch auf *Ja* festgelegt wird.

Diese Einstellungen wurden für die gemeinsame Verwendung entwickelt. Wenn der Patch angewendet wird und die Option *[!UICONTROL Use in Search]* auf *Nein* festgelegt ist, wird die Option *[!UICONTROL Use in Search Results Layered Navigation]* ausgeblendet, sodass sie funktioniert, als ob sie auch auf *Nein* festgelegt wäre.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie in Admin zu **[!UICONTROL Stores]** > **[!UICONTROL Attribute]** > **[!UICONTROL Product]** und erstellen Sie ein Attribut mit dem Typ Mehrfachauswahl und legen Sie Folgendes fest:

   * *[!UICONTROL Use in Search]= Nein*
   * *[!UICONTROL Use in Layered Navigation]= (Beliebige Option)*
   * *[!UICONTROL Use in Search Results Layered Navigation]= Ja*
   * *Name = Test_Attribut*
   * *Optionen*:
     * *Aufkleber*
     * *Auswahl*

1. Fügen Sie das neue Attribut zum Standardattributsatz hinzu.
1. Erstellen Sie zwei Produkte:

   1. Erstes Produkt:
      * Name = Aufkleber
      * Preis, Menge, Gewicht auf 1 setzen
      * Test_attribute = Option auswählen *Aufkleber*

   1. Zweites Produkt:
      * Name = Auswahl
      * Preis, Menge, Gewicht auf 1 setzen
      * Test_Attribute = beide Optionen auswählen

1. `catalogsearch_fulltext` Neuindizierung ausführen:

   `bin/magento indexer:reindex catalogsearch_fulltext`

1. Suche nach dem Wort *Aufkleber* in der Storefront.

<u>Erwartete Ergebnisse</u>:

Nur das Produkt *Aufkleber* wird zurückgegeben, da [!DNL Elasticsearch] das Test_Attribut nicht indiziert, wenn *[!UICONTROL Use in Search]* auf *Nein* gesetzt wurde.

<u>Tatsächliche Ergebnisse</u>:

Beide Produkte werden zurückgesendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
