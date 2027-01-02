---
title: 'ACSD-53636: Regulärer Preis wird auf Seite [!UICONTROL Product Listing] nicht angezeigt'
description: Wenden Sie den Patch ACSD-53636 an, um das Adobe Commerce-Problem zu beheben, bei dem der reguläre Preis für konfigurierbare Produkte mit untergeordneten Produkten mit Sonderpreisen nicht auf *[!UICONTROL Product Listing]*-Seiten angezeigt wird.
feature: Catalog Management, Products
role: Admin, Developer
exl-id: e6d66ae4-2c21-466a-b03c-a1f486e7fa29
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '403'
ht-degree: 0%
---
# ACSD-53636: Regulärer Preis wird auf Seite *[!UICONTROL Product Listing]* nicht angezeigt

Mit dem Patch ACSD-53636 wird das Problem behoben, dass der reguläre Preis für konfigurierbare Produkte mit untergeordneten Produkten mit Sonderpreisen auf *[!UICONTROL Product Listing]* Seiten nicht angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.43 installiert ist. Die Patch-ID ist ACSD-53636. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.4-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der reguläre Preis wird für konfigurierbare Produkte mit untergeordneten Produkten zu Sonderpreisen nicht auf *[!UICONTROL Product Listing]* Seiten angezeigt.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich bei der Administratorin an und gehen Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Catalog]** und erstellen oder öffnen Sie ein konfigurierbares Produkt.
2. Öffnen Sie das untergeordnete Produkt, fügen Sie allen oder einem untergeordneten Produkt einen Sonderpreis hinzu und speichern Sie das Produkt.
3. Wechseln Sie zu Frontend und öffnen Sie die Seite **[!UICONTROL Product Detail]** des konfigurierbaren Produkts. In den Farbfeldern des untergeordneten Produkts mit dem Sonderpreis wird das *[!UICONTROL Regular price]* gestrichen angezeigt (erwartet).
4. Wechseln Sie zu Frontend und öffnen Sie die Seite **[!UICONTROL Product Listing]** für das konfigurierbare Produkt mit einem Sonderpreis. Sie können sehen, dass die konfigurierbaren Produktmuster im Gegensatz zu *[!UICONTROL Product Detail Page]* und anderen einfachen Produkten nicht den regulären Preis anzeigen.

<u>Erwartete Ergebnisse</u>:

Auf der Seite *[!UICONTROL Product Listing]* zeigt das konfigurierbare Produkt den regulären Preis für sein untergeordnetes Produkt an.

<u>Tatsächliche Ergebnisse</u>:

Auf der Seite *[!UICONTROL Product Listing]* zeigt das konfigurierbare Produkt nicht den regulären Preis für sein untergeordnetes Produkt an.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
