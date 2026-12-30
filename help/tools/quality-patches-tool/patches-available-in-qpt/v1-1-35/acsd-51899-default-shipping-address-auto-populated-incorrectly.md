---
title: 'ACSD-51899: Standardmäßige Lieferadresse wurde falsch ausgefüllt'
description: Wenden Sie den Patch ACSD-51899 an, um das Problem in Adobe Commerce zu beheben, bei dem die standardmäßige Versandadresse automatisch mit einer falschen Adresse ausgefüllt wird.
feature: Checkout
role: Admin
exl-id: 14e48613-6af8-476c-978d-87c27a0b0d15
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '382'
ht-degree: 0%
---
# ACSD-51899: Standardmäßige Lieferadresse wurde falsch ausgefüllt

Mit dem Patch ACSD-51899 wird das Problem behoben, dass die standardmäßige Versandadresse automatisch mit einer falschen Adresse ausgefüllt wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-51899. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die standardmäßige Lieferadresse wird automatisch mit einer falschen Adresse ausgefüllt

<u>Schritte zur Reproduktion</u>:

1. Aktivieren Sie **Abholung im Geschäft** unter der Versandmethode.
1. *Lager* und *Quelle* erstellen.
1. Erstellen Sie ein Produkt und weisen Sie es der Quelle zu.
1. Fügen Sie ein Produkt zum Warenkorb hinzu.
1. Klicken Sie auf **Weiter zur Kasse** aus dem Mini-Warenkorb.
1. Geben Sie die Test-E-Mail-Adresse ein und wählen Sie **Pick-In-Store**.
1. Klicken Sie auf die Schaltfläche **Select Store** und wählen Sie einen Store-Speicherort aus, aus dem Sie auswählen können.
1. Klicken Sie auf die Schaltfläche **Weiter**.
1. Navigieren Sie zur **Startseite**, indem Sie auf das Store-Logo klicken.
1. Öffnen Sie den **Mini-Warenkorb**.
1. Klicken Sie auf den unteren Hyperlink namens **Warenkorb anzeigen und bearbeiten**.
1. Klicken Sie auf **Weiter zur Kasse**.
1. Klicken Sie auf der Versandseite auf die Schaltfläche Versand .

<u>Erwartete Ergebnisse</u>

Das Feld „Lieferadresse“ bleibt leer, mit Ausnahme von *Land, Region und Postleitzahl*.

<u>Tatsächliche Ergebnisse</u>

Die standardmäßige Versandadresse wird nach dem Aktualisieren der Seite automatisch mit der Adresse *Abholung im Geschäft* ausgefüllt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
