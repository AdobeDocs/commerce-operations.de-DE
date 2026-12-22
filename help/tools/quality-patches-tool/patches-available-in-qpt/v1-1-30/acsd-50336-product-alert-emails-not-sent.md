---
title: 'ACSD-50336: E-Mails zu Produktwarnungen werden nicht gesendet'
description: Wenden Sie den Patch ACSD-50336 an, um das Adobe Commerce-Problem zu beheben, bei dem die Benachrichtigungs-E-Mails für das Produkt nicht gesendet werden, wenn ein Produkt wieder auf Lager ist oder der Preis geändert wird.
feature: Communications, Personalization, Products
role: Admin
exl-id: 45dd12af-a3b2-4cfa-be90-af1c7b5f74b3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
  - id: f37757d8-3174-5335-b977-1161792f965d
    internal-label: Personalization
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# ACSD-50336: E-Mails zu Produktwarnungen werden nicht gesendet

Mit dem Patch ACSD-50336 wird das Problem behoben, dass keine E-Mails zu Warnungen gesendet werden, wenn ein Produkt wieder auf Lager ist oder der Preis geändert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 installiert ist. Die Patch-ID ist ACSD-50336. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p1 - 2.4.4-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

E-Mails zu Produktwarnungen werden nicht gesendet, wenn ein Produkt wieder auf Lager ist oder der Preis geändert wird.

<u>Voraussetzungen</u>:

Richten Sie Produktwarnhinweise ein, wenn ein Produkt wieder zum Lager hinzugefügt wird.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Kunde in der Storefront an.
1. Öffnen Sie ein nicht vorrätiges Produkt.
1. Um eine Benachrichtigung zu erhalten, wenn das Produkt *wieder auf Lager ist*, abonnieren.
1. Produkt von [!UICONTROL Admin] aktualisieren, um _wieder auf Lager zu sein_.

<u>Erwartete Ergebnisse</u>:

Der Kunde erhält eine E-Mail-Benachrichtigung, dass das Produkt *wieder auf Lager* ist.

<u>Tatsächliche Ergebnisse</u>:

Der Kunde erhält keine E-Mail-Benachrichtigung darüber, dass das Produkt *wieder auf Lager ist*. Im Protokoll wird der folgende Fehler angezeigt:

```text
report. CRITICAL: Magento\ProductAlert\Model\Mailing\ErrorEmailSender::execute(): Argument #2 ($storeId) must be of type int, string given, called in vendor/magento/module-product-alert/Model/Mailing/AlertProcessor.php on line 130 [] []
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
