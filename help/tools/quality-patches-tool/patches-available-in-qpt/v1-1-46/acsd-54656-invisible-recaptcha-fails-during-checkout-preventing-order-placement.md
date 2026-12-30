---
title: Unsichtbares [!DNL reCAPTCHA] schlägt beim Checkout fehl und verhindert die Auftragserteilung
description: Wenden Sie den Patch ACSD-54656 an, um das Adobe Commerce-Problem zu beheben, bei dem das unsichtbare [!DNL reCAPTCHA] beim Auschecken nicht ordnungsgemäß funktioniert, was die Platzierung einer Bestellung verhindert.
feature: Checkout, Gift
role: Admin, Developer
exl-id: 08850189-2e1b-4132-8d63-ce447b1f1211
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4fc0a729-4349-5307-bd06-1b4bfbaf5d0c
    internal-label: Gift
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
source-wordcount: '325'
ht-degree: 0%
---
# ACSD-54656: Invisible [!DNL reCAPTCHA] funktioniert beim Checkout nicht ordnungsgemäß, was die Platzierung einer Bestellung verhindert.

Der Patch ACSD-54656 behebt das Problem, dass das unsichtbare [!DNL reCAPTCHA] beim Auschecken nicht richtig funktioniert, was die Platzierung einer Bestellung verhindert. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.46 installiert ist. Die Patch-ID ist ACSD-54656. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.5-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Invisible [!DNL reCAPTCHA] funktioniert beim Checkout nicht ordnungsgemäß, was die Platzierung einer Bestellung verhindert.

<u>Schritte zur Reproduktion</u>:

1. Aktivieren Sie einen beliebigen Typ von [!DNL reCAPTCHA] für die Geschenkkarte auf der Seite [!UICONTROL Checkout].
1. Produkt zum Warenkorb hinzufügen und zur Seite **[!UICONTROL Checkout]** wechseln.
1. Erweitern Sie das Geschenkgutscheinformular und füllen Sie einen gültigen Geschenkgutschein aus.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL See balance and apply]**.

<u>Erwartete Ergebnisse</u>:

Geschenkkarte wurde erfolgreich angewendet.

<u>Tatsächliche Ergebnisse</u>:

Es wird eine Fehlermeldung angezeigt: *[!DNL reCAPTCHA]Validierung fehlgeschlagen, erneut versuchen*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
