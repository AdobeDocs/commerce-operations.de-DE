---
title: 'ACSD-46770: E-Mail zur Bestellbestätigung wird gesendet, auch wenn [!UICONTROL Email Order Confirmation] deaktiviert ist'
description: Wenden Sie den Patch „ACSD-46770“ an, um das Adobe Commerce-Problem zu beheben, bei dem E-Mails zur Bestellbestätigung gesendet werden, auch wenn [!UICONTROL Email Order Confirmation] nicht ausgewählt ist.
feature: Communications, Orders
role: Admin
exl-id: d25ca121-7551-417c-b598-d8ed3a3da969
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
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
source-wordcount: '330'
ht-degree: 0%
---
# ACSD-46770: E-Mail zur Bestellbestätigung wird gesendet, auch wenn **[!UICONTROL Email Order Confirmation]** deaktiviert ist

Der Patch „ACSD-46770“ behebt das Problem, dass Bestellungen als Gastbenutzer über die REST-API aufgegeben werden können, selbst wenn **[!UICONTROL Email Order Confirmation]** nicht ausgewählt ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 installiert ist. Die Patch-ID ist ACSD-46770. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Eine E-Mail zur Bestellbestätigung wird gesendet, auch wenn **[!UICONTROL Email Order Confirmation]** nicht ausgewählt ist.

<u>Schritte zur Reproduktion</u>:

1. Kundenkonto erstellen.
1. Gehen Sie zu **[!UICONTROL Sales]** > **[!UICONTROL Order]** und klicken Sie auf **[!UICONTROL Create New Order]**.
1. Select übernimmt den Kunden, fügt die Produkte zur Bestellung hinzu, gibt die Adresse ein und wählt die Versand- und Zahlungsmethoden aus.
1. Deaktivieren Sie vor dem Absenden der Bestellung das Kontrollkästchen **[!UICONTROL Email Order confirmation]**.
1. Klicken Sie auf **[!UICONTROL Submit Order]**, um die Bestellung zu erstellen.

<u>Erwartete Ergebnisse</u>:

Eine E-Mail zur Bestellbestätigung sollte nicht gesendet werden, wenn **[!UICONTROL Email Order Confirmation]** nicht ausgewählt ist.

<u>Tatsächliche Ergebnisse</u>:

Eine E-Mail zur Bestellbestätigung wird unabhängig vom deaktivierten Kontrollkästchen **[!UICONTROL Email Order Confirmation]** gesendet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
