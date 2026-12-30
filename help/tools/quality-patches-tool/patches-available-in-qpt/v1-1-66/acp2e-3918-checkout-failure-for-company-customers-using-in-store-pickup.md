---
title: 'ACP2E-3918: Checkout-Fehler für Firmenkunden, die die Abholung im Geschäft verwenden'
description: Wenden Sie den ACP2E-3918-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem der Checkout für angemeldete Firmenkunden, die eine Abholung im Geschäft ohne standardmäßige Rechnungsadresse verwenden, fehlschlägt.
feature: B2B, Companies, Purchase Orders
role: Admin, Developer
type: Troubleshooting
exl-id: b3a01d6d-4e25-4089-9f47-e898a8d7a76e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '325'
ht-degree: 0%
---
# ACP2E-3918: Checkout-Fehler für Firmenkunden, die die Abholung im Geschäft verwenden

Mit dem Patch ACP2E-3918 wird das Problem behoben, dass der Checkout für angemeldete Firmenkunden, die eine Abholung im Geschäft ohne standardmäßige Rechnungsadresse verwenden, fehlschlägt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 installiert ist. Die Patch-ID lautet ACP2E-3918. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Checkout schlägt fehl, wenn ein angemeldeter Firmenkunde ohne Standardadresse versucht, mit der Abholung im Geschäft eine Bestellung aufzugeben.

<u>Schritte zur Reproduktion</u>:

1. **[!UICONTROL Purchase Orders]** aktivieren.
1. Erstellen Sie eine **[!UICONTROL Company]** und aktivieren Sie **[!UICONTROL Purchase Orders]** dafür.
1. **[!UICONTROL Company User]** ohne gespeicherte Adressen erstellen.
1. Versandmethode **[!UICONTROL In-Store Delivery]** aktivieren.
1. Fügen Sie eine Inventarquelle hinzu.
1. Hinzufügen eines Lagerbestands.
1. Weisen Sie einem Produkt Inventar zu.
1. Melden Sie sich am Frontend als Unternehmensbenutzer an.
1. Produkte zu **[!UICONTROL Cart]** hinzufügen.
1. Zur Kasse gehen.
1. Select **[!UICONTROL In-Store Pick Up]** beim Versandschritt.
1. Zahlung ausführen.

<u>Erwartete Ergebnisse</u>:

Der Zahlungsschritt sollte beim Checkout erfolgreich geladen werden und in der Browser-Konsole sollten keine Fehler angezeigt werden.

<u>Tatsächliche Ergebnisse</u>:

Der Zahlungsschritt wird nicht geladen und die Browser-Konsole zeigt den folgenden JavaScript-Fehler an:

```text
        Uncaught TypeError: Unable to process binding "text: function(){return currentBillingAddress().street.join(', ') }"
        Message: Cannot read properties of undefined (reading 'join')
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
