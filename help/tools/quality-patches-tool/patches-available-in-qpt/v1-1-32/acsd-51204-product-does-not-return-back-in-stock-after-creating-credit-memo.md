---
title: 'ACSD-51204: Das Produkt wird nach der Erstellung der Gutschrift nicht wieder auf Lager zurückgegeben'
description: Wenden Sie den ACSD-51204 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem das Produkt nach der Erstellung der Gutschrift nicht wieder auf Lager ist.
feature: Orders, Products, Returns
role: Admin
exl-id: a4dba28c-c239-4812-8b3a-ce0493f9b1aa
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '363'
ht-degree: 0%
---
# ACSD-51204: Das Produkt wird nach der Erstellung der Gutschrift nicht wieder auf Lager zurückgegeben

Mit dem Patch des ACSD-51204 wird das Problem behoben, dass das Produkt nach der Erstellung der Gutschrift nicht wieder auf Lager ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.32 installiert ist. Die Patch-ID ist ACSD-51204. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das ausverkaufte Produkt wird nach der Erstellung der Gutschrift nicht wieder auf Lager zurückgegeben.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie **[!UICONTROL Adobe Commerce]** und aktivieren Sie **[!UICONTROL Inventory Management Module]** nur mit der standardmäßigen *Quelle* und *Lager*.
1. Eine **[!UICONTROL new product]** mit einer Menge von *10* hinzufügen.
1. Produkt dem **[!UICONTROL default stock]** zuweisen.
1. Fügen Sie das Produkt in der Storefront zum Warenkorb hinzu und bestellen Sie eine ganze verfügbare Menge von 10 Stück.
1. Generieren Sie im Admin-Bedienfeld eine *Rechnung* und *Sendung* für die Bestellung.
1. Erstellen Sie eine **[!UICONTROL Credit Memo]**, wobei das Kontrollkästchen *Zurück an Lager* für alle Elemente aktiviert ist.
1. Überprüfen Sie in der Admin-Liste die **[!UICONTROL Salable Quantity]** des Produkts.

<u>Erwartete Ergebnisse</u>:

Die verkaufsfähige Menge des Produkts muss auf *10* zurückgehen.

<u>Tatsächliche Ergebnisse</u>:

Die verkaufsfähige Menge des Produkts bleibt als *0* erhalten.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
