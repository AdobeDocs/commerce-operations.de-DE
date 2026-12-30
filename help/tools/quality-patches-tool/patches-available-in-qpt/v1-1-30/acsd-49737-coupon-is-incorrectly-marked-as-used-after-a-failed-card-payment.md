---
title: 'ACSD-49737: Der Gutschein wird nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als verwendet gekennzeichnet'
description: Wenden Sie den Patch ACSD-49737 an, um das Adobe Commerce-Problem zu beheben, bei dem der Coupon nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als verwendet gekennzeichnet ist.
feature: Orders, Payments
role: Admin
exl-id: 09060026-8d64-49f6-a85a-3230a52030fb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
# ACSD-49737: Der Gutschein wurde nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als *verwendet* gekennzeichnet

Der Patch „ACSD-49737“ behebt das Problem, dass der Coupon nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als *Verwendet* gekennzeichnet ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 installiert ist. Die Patch-ID ist ACSD-49737. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.1-p1 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Coupon wird nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als *Verwendet* gekennzeichnet.

<u>Voraussetzungen</u>:

1. Methode **[!UICONTROL Braintree sandbox payment]** konfigurieren.
1. Stellen Sie sicher, dass der Verbraucher [*sales.rule.update.coupon.usage*](https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/message-queues/consumers.html?lang=de) eingerichtet ist und ausgeführt wird.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine **[!UICONTROL Cart Price Rule]** mit automatisch generierten Couponcodes.
1. Melden Sie sich als Kunde an.
1. Produkt(e) zum Warenkorb hinzufügen.
1. Anwenden eines automatisch generierten Couponcodes.
1. Versuchen Sie, eine Bestellung mit einer fehlgeschlagenen Zahlung aufzugeben.
1. Überprüfen Sie die Couponnutzung auf der Registerkarte **[!UICONTROL Manage Coupon Codes]** in **[!UICONTROL Cart Price Rule]**.

<u>Erwartete Ergebnisse</u>:

Der Coupon sollte nicht als *Verwendet* gekennzeichnet werden, wenn die Zahlung fehlgeschlagen ist.

<u>Tatsächliche Ergebnisse</u>:

* Gutschein-Code sagt - Verwendet: *Ja*, Verwendet: *1*
* Der Couponcode ist nur für eine einmalige Verwendung gültig.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Zusätzliche Schritte nach der Patch-Installation erforderlich

(Dieser Abschnitt ist optional. Nach der Anwendung des Patches sind möglicherweise einige Schritte erforderlich, um das Problem zu beheben.) 

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
