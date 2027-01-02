---
title: 'ACSD-60673: Problem mit [!UICONTROL Cart Price Rule] behoben für mehrere Zahlungsmethoden an der Kasse'
description: Wenden Sie den Patch „ACSD-60673“ an, um das Adobe Commerce-Problem zu beheben, bei dem die Rabatte von einer [!UICONTROL Cart Price Rule], die eine Zahlungsmethode-Bedingung verwenden, nicht immer in den Gesamtwerten aufgeführt sind.
feature: Price Rules
role: Admin, Developer
exl-id: 2fe27959-5e5f-4d25-9f56-b0f8319fd562
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '392'
ht-degree: 0%
---
# ACSD-60673: Problem mit [!UICONTROL Cart Price Rule] behoben für mehrere Zahlungsmethoden an der Kasse

Mit dem Patch „ACSD-60673“ wird das Problem behoben, dass die Rabatte von einer [!UICONTROL Cart Price Rule], die eine Zahlungsmethode-Bedingung verwenden, nicht immer in den Gesamtwerten aufgeführt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.52 installiert ist. Die Patch-ID ist ACSD-60673. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der [!UICONTROL Cart Price Rule] für mehrere Zahlungsmethoden an der Kasse gilt nicht ordnungsgemäß für die spezifische Zahlungsmethode.

<u>Voraussetzungen</u>

Stellen Sie sicher, dass in **[!UICONTROL Multiple Payment Methods]** > **[!UICONTROL Money Order]** und **[!UICONTROL Bank Transfer]** aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. **[!UICONTROL Multiple Payment Methods]** aktivieren.
1. *[!UICONTROL Cart Price Rule]* erstellen.
   * **[!UICONTROL Conditions]** festlegen : Zahlungsmethode auf **[!UICONTROL Money Order]** (oder Banküberweisung)
   * Select **[!UICONTROL Actions]** = *25%* Rabatt auf alle Produkte
1. Erstellen eines virtuellen Produkts.
1. Um ein neues Angebot und einen neuen Gastkunden *[!UICONTROL Status]* zu kopieren, gehen Sie zur Storefront und löschen Sie Cookies.
1. Fügen Sie das virtuelle Produkt zum Warenkorb hinzu.
1. Weiter zu *Checkout*.
1. Klicken Sie auf die Zahlungsmethode, die in der *[!UICONTROL Cart Price Rule]* definiert wurde.
1. *[!UICONTROL Billing Address]* aktualisieren.
1. Stellen Sie sicher, dass der Rabatt im Gesamtbetrag sichtbar ist.
1. Klicken Sie auf das Kontrollkästchen, um die Zahlungsmethode zu ändern.
1. Überprüfen Sie, ob der Rabatt sichtbar ist.

<u>Erwartete Ergebnisse</u>:

Der Rabatt wird in *Gesamtsummen* angezeigt, nachdem Sie auf das Kontrollkästchen geklickt haben, um zu einer anwendbaren Zahlungsmethode zu wechseln.

<u>Tatsächliche Ergebnisse</u>:

Der Rabatt ist in den *Gesamtwerten* nicht sichtbar.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
