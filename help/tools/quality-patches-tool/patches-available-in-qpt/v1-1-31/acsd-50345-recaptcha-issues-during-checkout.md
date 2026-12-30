---
title: 'ACSD-50345: reCAPTCHA-Probleme während des Checkouts'
description: Wenden Sie den ACSD-50345 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die reCAPTCHA-v2- und -v3-Validierungen beim Aufgeben von Bestellungen und während des Checkouts fehlschlagen.
feature: Checkout, Orders
role: Admin
exl-id: eae9a6ad-0999-4581-b3c0-7667ee7beb54
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '411'
ht-degree: 0%
---
# ACSD-50345: reCAPTCHA-Probleme während des Checkouts

Mit dem Patch ACSD-50345 wird das Problem behoben, dass die Validierungen von reCAPTCHA v2 und v3 beim Aufgeben von Bestellungen und während des Checkouts fehlschlagen. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.31 installiert ist. Die Patch-ID ist ACSD-50345. Beachten Sie, dass das Problem teilweise in Adobe Commerce 2.4.6 behoben wurde und in Adobe Commerce 2.4.7 vollständig behoben sein soll.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.5-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

**#1**

Google reCAPTCHA v2 wird nach dem Übermitteln einer fehlgeschlagenen Zahlung nicht neu geladen.

<u>Schritte zur Reproduktion</u>

1. **[!UICONTROL Google reCAPTCHA v2]** konfigurieren (*Ich bin kein Roboter*).
1. Aktivieren Sie **[!UICONTROL reCAPTCHA]** für den Checkout.
1. Versuchen Sie, eine Bestellung aufzugeben, ohne auf **[!UICONTROL reCAPTCHA]** zu klicken.
1. Nachdem der Benutzer die Fehlermeldung für das fehlende reCAPTCHA erhalten hat (*reCAPTCHA-Validierung fehlgeschlagen, versuchen Sie es erneut*), klicken Sie auf **[!UICONTROL reCAPTCHA]** und versuchen Sie dann, eine Bestellung aufzugeben.

<u>Erwartete Ergebnisse</u>

Die Bestellung wird nicht mit einem falschen reCAPTCHA aufgegeben.

<u>Tatsächliche Ergebnisse</u>

Es wird ein Fehler ausgelöst - *reCAPTCHA-Validierung fehlgeschlagen. Bitte erneut versuchen* und *Kein solcher Warenkorb mit ID = 4*

**#2**

Google reCAPTCHA v3 Invisible funktioniert nicht beim Checkout und die Bestellung kann nicht aufgegeben werden. `PlaceOrder` Ereignis wird nicht ausgelöst.

<u>Schritte zur Reproduktion</u>

1. Konfigurieren Sie **[!UICONTROL reCAPTCHA v3 Invisible]** über **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Security]**.
1. Aktivieren Sie **[!UICONTROL reCAPTCHA v3 Invisible]** für das Auschecken/Platzieren einer Bestellung auf der Registerkarte **[!UICONTROL Storefront]**.
1. Versuchen Sie, eine Bestellung mit der Zahlungsmethode [!UICONTROL Check/Money order] aufzunehmen.

<u>Erwartete Ergebnisse</u>

Die Bestellung sollte bei aktiviertem **[!UICONTROL reCAPTCHA]** erfolgen.

<u>Tatsächliche Ergebnisse</u>

Nachdem Sie auf die Schaltfläche **[!UICONTROL Place Order]** geklickt haben, wird sie deaktiviert, und es passiert nichts weiter.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
