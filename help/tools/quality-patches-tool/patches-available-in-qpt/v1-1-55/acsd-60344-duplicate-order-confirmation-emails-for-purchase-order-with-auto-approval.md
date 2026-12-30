---
title: 'ACSD-60344: E-Mails zur Bestellbestätigung bei Verwendung von [!UICONTROL Purchase Order] mit automatischer Genehmigung duplizieren'
description: Wenden Sie den Patch „ACSD-60344“ an, um das Problem zu beheben, dass doppelte Bestellbestätigungs-E-Mails gesendet werden, wenn ein [!UICONTROL Purchase Order] mit automatischer Genehmigung verwendet wird.
feature: Purchase Orders
role: Admin, Developer
exl-id: c4d415ee-b1ac-4094-9209-19b91f9a7666
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
subfeature_v2:
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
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
source-wordcount: '282'
ht-degree: 0%
---
# ACSD-60344: E-Mails zur Bestellbestätigung bei Verwendung von *[!UICONTROL Purchase Order]* mit automatischer Genehmigung duplizieren

Der Patch „ACSD-60344“ behebt das Problem, dass doppelte E-Mails zur Bestellbestätigung gesendet werden, wenn ein *[!UICONTROL Purchase Order]* mit automatischer Genehmigung verwendet wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 installiert ist. Die Patch-ID ist ACSD-60344. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p4

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3


{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Bei Verwendung von *[!UICONTROL Purchase Order]* mit automatischer Validierung werden doppelte Bestätigungs-E-Mails für Bestellungen gesendet.

<u>Voraussetzungen</u>

Aktivieren Sie B2B-Module und *[!UICONTROL Purchase Order]*.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein Unternehmenskonto und aktivieren Sie dafür *[!UICONTROL Purchase Order]*.
1. Erstellen Sie ein reguläres Benutzerkonto und fügen Sie es dem Unternehmenskonto als Firmenbenutzer hinzu.
1. Mit diesem Konto eine Bestellung aufgeben.
1. Cron ausführen und E-Mails überprüfen.

<u>Erwartete Ergebnisse</u>:

Pro Bestellung wird nur eine Bestätigungs-E-Mail empfangen.

<u>Tatsächliche Ergebnisse</u>:

Zwei Bestätigungs-E-Mails gehen ein.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
