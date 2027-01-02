---
title: 'ACSD-52824: Deaktivierte Zahlungsmethoden für Firmenkunden angezeigt'
description: Wenden Sie den Patch ACSD-52824 an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL PayPal Express], [!DNL Google Pay] und [!DNL Apple Pay] Zahlungsmethoden für Firmenkunden angezeigt werden, obwohl sie in den Unternehmenseinstellungen deaktiviert sind.
feature: Payments, B2B, Shopping Cart
role: Admin, Developer
exl-id: 39d67de6-1796-4067-ae7a-ef17fcf794e5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '386'
ht-degree: 0%
---
# ACSD-52824: Deaktivierte Zahlungsmethoden für Firmenkunden angezeigt

Der Patch „ACSD-52824“ behebt das Problem, dass [!DNL PayPal Express], [!DNL Google Pay] und [!DNL Apple Pay] Zahlungsmethoden für Firmenkunden angezeigt werden, obwohl sie in den Unternehmenseinstellungen deaktiviert sind. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.45 installiert ist. Die Patch-ID ist ACSD-52824. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Für Firmenkunden werden deaktivierte Zahlungsmethoden angezeigt.

<u>Schritte zur Reproduktion</u>:

1. [!DNL PayPal Express Checkout] konfigurieren und aktivieren. Navigieren Sie zu **[!UICONTROL Basic Settings]** > wählen Sie **[!DNL PayPal Express Checkout]** aus und legen Sie die Option für **[!UICONTROL Display on Shopping Cart]** auf *Ja* fest.
1. [!DNL Braintree] konfigurieren und [!DNL Apple Pay] und [!DNL Google Pay] bis [!DNL Braintree] aktivieren.
1. Navigieren Sie zu **[!UICONTROL Customers]** > **[!UICONTROL Companies]** und erstellen Sie eine neue Firma.
1. Klicken Sie auf **[!UICONTROL Advanced Settings]**, suchen Sie **[!UICONTROL Applicable Payment Methods]** und wählen Sie **[!UICONTROL Selected Payment Methods]** aus.
1. Wählen Sie unter **[!UICONTROL Selected Payment Methods]** die aktivierten Zahlungsmethoden aus, die nicht mit *[!DNL PayPal Express Checkout]*, *[!DNL Apple Pay]* oder *[!DNL Google Pay]* verknüpft sind. Wählen Sie beispielsweise **[!UICONTROL Check/Money Order]**.
1. Erstellen Sie nach Auswahl der entsprechenden Zahlungsmethoden einen neuen Kunden und verknüpfen Sie ihn mit dem zuvor erstellten Unternehmen.
1. Melden Sie sich bei dem mit dem Unternehmen verbundenen Kundenkonto an und fahren Sie mit dem Hinzufügen von Artikeln zum Warenkorb fort.
1. Achten Sie beim Checkout auf den Mini-Warenkorb, den Warenkorb und den Zahlungsschritt.

<u>Erwartete Ergebnisse</u>:

Die Zahlungsoptionen von [!DNL PayPal] und [!DNL Braintree] sind im Mini-Warenkorb und -Warenkorb nicht sichtbar.

<u>Tatsächliche Ergebnisse</u>:

Zahlungsoptionen von [!DNL PayPal] und [!DNL Braintree] bleiben im Mini-Warenkorb und im Warenkorb sichtbar.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
