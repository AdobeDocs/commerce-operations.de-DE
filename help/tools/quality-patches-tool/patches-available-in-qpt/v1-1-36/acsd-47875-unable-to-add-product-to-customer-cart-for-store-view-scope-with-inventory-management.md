---
title: 'ACSD-47875: Produkt kann nicht zum Warenkorb hinzugefügt werden, um den Umfang der Store-Ansicht bei der Bestandsverwaltung zu ermitteln.'
description: Wenden Sie den Patch ACSD-47875 an, um das Adobe Commerce-Problem zu beheben, dass ein Produkt nicht von Admin aus zu einem Warenkorb hinzugefügt werden kann, um einen bestimmten Bereich von Store-Ansichten bei der Bestandsverwaltung zu verwenden.
feature: Inventory, Shopping Cart, Products
role: Admin, Developer
exl-id: 10862e09-d561-4ed5-ab6f-cf002fae6850
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '442'
ht-degree: 0%
---
# ACSD-47875: Produkt kann nicht zum Warenkorb hinzugefügt werden, um den Umfang der Store-Ansicht bei der Bestandsverwaltung zu ermitteln.

Mit dem Patch ACSD-47875 wird das Problem behoben, dass ein Produkt für einen bestimmten Store-Ansichtsumfang bei der Bestandsverwaltung nicht vom Administrator zu einem Kundenwagen hinzugefügt werden kann. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.36 installiert ist. Die Patch-ID ist ACSD-47875. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Admin-Benutzende können mit der Funktion **[!UICONTROL Manage Shopping Cart]** in der Admin für einen bestimmten Store-Ansichtsumfang mit installiertem MSI kein Produkt zum Warenkorb hinzufügen.

<u>Voraussetzungen</u>:

[!DNL Adobe Commerce Inventory Management (MSI)] Module sind installiert und aktiviert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Website, einen Store und eine Store-Ansicht.
1. Erstellen Sie eine weitere Quelle außer *Standard*.
1. Erstellen Sie ein neues Lager und weisen Sie es der neuen Website und der neuen Quelle zu.
1. Erstellen Sie einen neuen Kunden für die neue Website.
1. Weisen Sie ein Produkt nur der neuen Website zu und heben Sie die Zuweisung zur Standardwebsite auf.

   * Weisen Sie die neue Quelle zu und legen Sie die Menge *über 0* für die neue Quelle und *0* für die Standardquelle fest.

1. Navigieren Sie zur Seite **[!UICONTROL Customer Edit]** in der Admin Console. Klicken Sie auf **[!UICONTROL Manage Shopping Cart]**.
1. Ändern Sie den Bereich für die Store-Ansicht in die neue Store-Ansicht.
1. Wechseln Sie zum Abschnitt **[!UICONTROL Products]** und suchen Sie nach dem Produkt.
1. Select das Produkt und klicken Sie auf **[!UICONTROL Add selections to my cart]**.

<u>Erwartete Ergebnisse</u>:

Das Produkt wird dem Warenkorb hinzugefügt.

<u>Tatsächliche Ergebnisse</u>:

* Folgender Fehler wird ausgegeben: *Das Produkt, das Sie hinzufügen möchten, ist nicht verfügbar.*
* Das Produkt wird nicht zum Warenkorb hinzugefügt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
