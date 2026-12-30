---
title: 'ACSD-49849: Kunden-E-Mail wurde durch PayPal-E-Mail ersetzt'
description: Wenden Sie den ACSD-49849 Patch an, um das Problem zu beheben, bei dem die Kunden-E-Mail durch die PayPal-E-Mail ersetzt wurde, wenn Sie über GraphQL eine Bestellung mit PayPal Express aufgeben.
feature: Admin Workspace, Communications, Orders, Payments
role: Admin
exl-id: 1d7a2bde-892a-4ded-a4b4-9450989c8aee
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '387'
ht-degree: 0%
---
# ACSD-49849: Kunden-E-Mail wird durch E-Mail [!DNL PayPal] ersetzt

Mit dem Patch ACSD-49849 wird das Problem behoben, dass die E-Mail-Adresse eines Kunden durch eine E-Mail-Adresse [!DNL PayPal's] ersetzt wird, wenn eine Bestellung über GraphQL bei [!DNL PayPal Express] aufgegeben wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 installiert ist. Die Patch-ID ist ACSD-49849. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.5-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die E-Mail-Adresse eines Kunden wird durch eine [!DNL PayPal's]-E-Mail ersetzt, wenn über GraphQL eine Bestellung bei [!DNL PayPal Express] aufgegeben wird.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Payments]**.
1. [!DNL PayPal Express] aktivieren und konfigurieren und **[!UICONTROL Payment Action]** = **[!UICONTROL Sale]** festlegen.
1. Wechseln Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** und erstellen Sie ein einfaches Produkt.
1. Schließen Sie den Gast-Checkout mit GraphQL ab. Weitere Informationen finden Sie im Tutorial zum [Checkout für GraphQL](https://developer.adobe.com/commerce/webapi/graphql/tutorials/checkout/) in der Entwicklerdokumentation für Adobe Commerce.
1. Verwenden Sie [!DNL PayPal Express] als Zahlungsmethode.
1. Beachten Sie die E-Mail, die Sie in dem Schritt verwendet haben, in dem Sie [&#x200B; Ihre E-Mail für den Warenkorb eingerichtet haben](https://developer.adobe.com/commerce/webapi/graphql/tutorials/checkout/set-email-address/), in der Entwicklerdokumentation von Adobe Commerce.
1. Nachdem die Bestellung aufgegeben wurde, wenden Sie sich an den Adobe Commerce-Administrator und überprüfen Sie die E-Mail in der erstellten Bestellung.

<u>Erwartete Ergebnisse</u>:

Die E-Mail entspricht der E-Mail-Adresse, die beim Auschecken festgelegt wurde.

<u>Tatsächliche Ergebnisse</u>:

Die E-Mail, die während des Checkouts gesetzt wurde, wird durch die E-Mail überschrieben, die im Konto [!DNL PayPal] gesetzt wurde.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
