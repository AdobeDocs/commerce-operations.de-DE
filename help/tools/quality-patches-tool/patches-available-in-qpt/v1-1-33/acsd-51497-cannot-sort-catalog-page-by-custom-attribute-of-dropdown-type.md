---
title: 'ACSD-51497: Katalogseite kann nicht nach benutzerdefiniertem Attribut des Typs Dropdown sortiert werden'
description: Wenden Sie den Patch ACSD-51497 an, um das Adobe Commerce-Problem zu beheben, bei dem ein Kunde eine Katalogseite nicht nach benutzerdefinierten Attributen des Typs Dropdown sortieren kann.
feature: Attributes, Cache, Catalog Management, Categories
role: Developer
exl-id: c66a7e04-fd2a-47be-8f7a-7982780a5414
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '412'
ht-degree: 0%
---
# ACSD-51497: Katalogseite kann nicht nach benutzerdefiniertem Attribut vom Typ *Dropdown* sortiert werden

Mit dem Patch „ACSD-51497“ wird das Problem behoben, dass ein Kunde eine Katalogseite nicht nach einem benutzerdefinierten Attribut des Typs *Dropdown* sortieren kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 installiert ist. Die Patch-ID ist ACSD-51497. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.3.7-p4, 2.4.1 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Ein Kunde kann eine Katalogseite nicht nach einem benutzerdefinierten Attribut des Typs *Dropdown* sortieren.

<u>Schritte zur Reproduktion</u>

1. Erstellen Sie etwa sechs einfache Produkte und weisen Sie sie einer einzelnen Kategorie zu.
1. Erstellen Sie ein Produktattribut, um es als Sortieroption zu den Auflistungsseiten hinzuzufügen.

   * Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Add New Attribute]**.
   * Legen Sie auf der Registerkarte **[!UICONTROL Properties]** Folgendes fest:

     * *[!UICONTROL Default Label]* = *Test*
     * *[!UICONTROL Catalog Input Type]* für Store-Inhaber = *Dropdown*
     * *[!UICONTROL Options]*:

       * *Erste*
       * *Sekunde*
       * *Drittel*
       * *Vierter*

   * Legen Sie auf der Registerkarte **[!UICONTROL Storefront Properties]** Folgendes fest:

     * *[!UICONTROL Used for sorting in product listing]* = *Ja*
     * Belassen Sie alle anderen Optionen als *Standard*.

1. Weisen Sie das Attribut *test* dem Attribut *Standard* zu, das in **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Attribute Set]** festgelegt ist.
1. Konfigurieren Sie die Produkte so, dass sie *test*-Attributwerte haben.

   * SKU: s00001, Test: 4.
   * SKU: s00002, Test: dritter
   * SKU: s00003, Test: Sekunde
   * SKU: s00004, Test: zuerst
   * SKU: s00005, Test: 4.
   * SKU: s00006, Test: dritter

1. Neuindizieren und Cache löschen.
1. Zur Kategorie in der Storefront gehen.
1. Sortieren Sie nach dem Attribut *test*.

<u>Erwartete Ergebnisse</u>:

Die Produkte werden nach dem Attribut *test* sortiert.

<u>Tatsächliche Ergebnisse</u>:

Die Produkte werden nicht nach dem Attribut *test* sortiert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
