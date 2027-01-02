---
title: 'ACSD-60632: Bei jedem Bestellversuch gespeicherte Adresse'
description: Wenden Sie den Patch ACSD-60632 an, um das Adobe Commerce-Problem zu beheben, bei dem bei jedem Bestellplatzierungsversuch eine neue Adresse gespeichert wird, unabhängig davon, ob die Bestellung erfolgreich erstellt wurde oder nicht.
feature: Orders, Products
role: Admin, Developer
exl-id: 9b623a1c-594f-47ed-82b4-d11ba20f3a58
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '400'
ht-degree: 0%
---
# ACSD-60632: Bei jedem Bestellversuch gespeicherte Adresse

Mit dem Patch ACSD-60632 wird das Problem behoben, dass bei jedem Bestellplatzierungsversuch eine neue Adresse gespeichert wird, unabhängig davon, ob die Bestellung erfolgreich erstellt wurde oder nicht. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.51 installiert ist. Die Patch-ID ist ACSD-60632. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p8 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Bei jedem Versuch einer Bestellplatzierung wird im System ein neuer Adresseintrag gespeichert, unabhängig davon, ob die Bestellung erfolgreich erstellt wurde.

<u>Schritte zur Reproduktion</u>:

1. **[!DNL PayPal Payflow Link]** Zahlungsmethode aktivieren:
   * Auf einem lokalen Computer kann das System ohne eine echte IP keine API-Aufrufe von [!DNL PayPal Payflow Link] empfangen.
1. Erstellen Sie ein einfaches Produkt.
1. Erstellen Sie einen registrierten Kunden ohne Adresse.
1. Fügen Sie das Produkt zum Warenkorb hinzu.
1. Zur Kasse gehen.
1. Geben Sie die Adresse ein. Stellen Sie sicher, dass bei diesem Schritt die erste Adresse erstellt wird.
1. Wählen Sie auf der Seite *[!UICONTROL Review and Payments]* das Optionsfeld **[!UICONTROL Credit Card (Payflow Link)]** aus.
1. Klicken Sie auf **[!UICONTROL Continue]**:
   * Die Checkout-Seite kehrt zum Schritt *[!UICONTROL Review and Payments]* mit der vorausgefüllten Adresse und der erwarteten Fehlermeldung zurück.
1. Optionsfeld für Select *[!UICONTROL Credit Card (Payflow Link)]* erneut.
1. Klicken Sie auf **[!UICONTROL Continue]**.

<u>Erwartete Ergebnisse</u>:

Beim zweiten Platzierungsversuch wird keine neue Adresse erstellt.

<u>Tatsächliche Ergebnisse</u>:

Nach jedem Bestell-Platzierungsversuch wird eine neue Adresse erstellt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=de) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
