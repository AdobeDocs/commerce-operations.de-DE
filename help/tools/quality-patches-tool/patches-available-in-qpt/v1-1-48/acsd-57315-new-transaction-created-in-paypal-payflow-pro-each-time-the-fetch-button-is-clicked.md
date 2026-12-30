---
title: 'ACSD-57315: In [!DNL PayPal Payflow Pro] wird jedes Mal, wenn auf die Schaltfläche zum Abrufen geklickt wird, eine neue Transaktion erstellt'
description: Wenden Sie den Patch „ACSD-57315“ an, um das Adobe Commerce-Problem zu beheben, bei dem in [!DNL PayPal Payflow Pro] jedes Mal, wenn im Bildschirm „Transaktion anzeigen“ in [!UICONTROL Admin] auf die Schaltfläche „Abrufen“ geklickt wird, eine neue Transaktion erstellt wird.
feature: Payments
role: Admin, Developer
exl-id: 1fb8a5af-fda1-4c24-859d-d45424bde12f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
source-wordcount: '344'
ht-degree: 0%
---
# ACSD-57315: In [!DNL PayPal Payflow Pro] wird jedes Mal, wenn auf die Schaltfläche zum Abrufen geklickt wird, eine neue Transaktion erstellt

Mit dem Patch „ACSD-57315“ wird das Problem behoben, dass in [!DNL PayPal Payflow Pro] jedes Mal, wenn im Bildschirm „Transaktion anzeigen“ in [!UICONTROL Admin] auf die Schaltfläche „Abrufen“ geklickt wird, eine neue Transaktion erstellt wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.48 installiert ist. Die Patch-ID ist ACSD-57315. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.5.0 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

In [!DNL PayPal Payflow Pro] wird jedes Mal eine neue Transaktion erstellt, wenn auf dem Bildschirm „Transaktion anzeigen“ in [!UICONTROL Admin] auf die Schaltfläche „Abrufen“ geklickt wird.

<u>Schritte zur Reproduktion</u>:

1. [!DNL PayPal Payflow Pro] konfigurieren.
1. Legen Sie die Transaktionsmethode auf *[!UICONTROL Sale]* fest.
1. Bestellung mit *Kreditkarte*.
1. Transaktion von [!UICONTROL Admin] öffnen.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Fetch]**.
1. Konto [!DNL PayPal] auf Transaktionen im Zusammenhang mit der aufgegebenen Bestellung überprüfen.

<u>Erwartete Ergebnisse</u>:

Es wird keine neue Zahlungsbuchung erstellt.

<u>Tatsächliche Ergebnisse</u>:

Für eine bereits bezahlte Bestellung wird eine neue Zahlungsbuchung erstellt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
