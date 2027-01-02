---
title: 'ACSD-51819: Mehrere Bestellungen mit einer einzigen Anführungszeichen-ID aufgeben'
description: Wenden Sie den ACSD-51819 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem mehrere Bestellungen über dieselbe Angebots-ID aufgegeben werden können.
feature: Orders, Checkout
role: Admin, Developer
exl-id: dbca8790-d947-4104-bba9-b29abcfc0344
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '357'
ht-degree: 0%
---
# ACSD-51819: Mehrere Bestellungen mit einer einzigen Anführungszeichen-ID aufgeben

Der Patch ACSD-51819 behebt das Problem, dass mehrere Bestellungen über dieselbe Angebots-ID aufgegeben werden können. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.41 installiert ist. Die Patch-ID ist ACSD-51819. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p2, 2.4.5-p5, 2.4.6, 2.4.6-p4, 2.4.7-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.4-p11, 2.4.5-p3 - 2.4.5-p10, 2.4.6 - 2.4.6-p8, 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Es können mehrere Bestellungen mit derselben Angebotskennung aufgegeben werden.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Benutzer an.
1. Fügen Sie Artikel zum Warenkorb hinzu und fahren Sie mit dem Checkout fort.
1. Wählen Sie eine Zahlungsmethode aus, klicken Sie jedoch nicht auf die Schaltfläche **[!UICONTROL Place Order]**.
1. Melden Sie sich bei demselben Konto in einem anderen Browser an.
1. Zur Kasse gehen Sie mit denselben Elementen, ohne auf die Schaltfläche **[!UICONTROL Place Order]** zu klicken.
1. Klicken Sie auf beiden Systemen gleichzeitig auf die Schaltfläche **[!UICONTROL Place Order]**.
1. Validieren Sie die in beiden Browsern aufgegebenen Bestellungen.

<u>Erwartete Ergebnisse</u>:

Nur die erste Bestellung aus einem Browser wird erfolgreich verarbeitet.

<u>Tatsächliche Ergebnisse</u>:

In beiden Browsern wurden Bestellungen aufgegeben.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
