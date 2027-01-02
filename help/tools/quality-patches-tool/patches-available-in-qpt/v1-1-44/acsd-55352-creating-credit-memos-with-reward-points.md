---
title: 'ACSD-55352: Erstellen von Gutschriften mit Belohnungspunkten'
description: Wenden Sie den Patch von ACSD-55352 an, um das Problem in Adobe Commerce zu beheben, bei dem sich nach dem Erstellen einer teilweisen Gutschrift mit Kundenbelohnungspunkten der Bestellstatus in „Geschlossen“ ändert und die Optionen für die Gutschrift von der Admin-Bestellseite verschwinden.
feature: Checkout, Orders
role: Admin, Developer
exl-id: bee0c4be-11ec-4dcb-9b3c-7af26676cee9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '447'
ht-degree: 1%
---
# ACSD-55352: Erstellen von Gutschriften mit Belohnungspunkten

Der Patch von ACSD-55352 behebt das Problem, dass sich nach dem Erstellen einer teilweisen Gutschrift mit Kundenbelohnungspunkten der Bestellstatus in *Geschlossen* ändert und die Optionen für die Gutschrift von der Admin-Bestellseite verschwinden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.44 installiert ist. Die Patch-ID ist ACSD-55352. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Nach dem Erstellen einer teilweisen Gutschrift mit Belohnungspunkten für Kunden ändert sich der Bestellstatus in *Geschlossen* und die Optionen für die Gutschrift verschwinden von der Admin-Bestellseite.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich beim Adobe Commerce Admin an.
2. Wechseln Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Other Setting]** > **[!UICONTROL Reward Exchange Rates]** > **[!UICONTROL Add New Rate]**.
3. Fügen Sie zwei Tarife hinzu:
   * *[!UICONTROL First]*:
     * *[!UICONTROL Direction]* = *Punkte auf Währung*
     * *[!UICONTROL Rate]* = *100*
     * *[!UICONTROL Upper Boundary]* = *100*
   * *[!UICONTROL Second]*:
     * *[!UICONTROL Direction]* = *Währung zu Punkten*
     * *[!UICONTROL Rate]* = *100*
     * *[!UICONTROL Upper Boundary]* = *100*
4. Erstellen Sie ein einfaches Produkt zum Preis von *$100* und mit *Menge* : *100*.
5. Erstellen Sie einen Kunden aus der Storefront.
6. Gehen Sie erneut zum Backend: **[!UICONTROL Customers]** > **[!UICONTROL All Customers]** > **[!UICONTROL Edit]** > **[!UICONTROL Reward Points]** > **[!UICONTROL Update Points]** > Fügen Sie *100* hinzu und speichern Sie den Kunden.
7. Wechseln Sie zur Storefront und melden Sie sich als zuvor vom Kunden erstellter Benutzer an.
8. Fügen Sie das Produkt mit *Menge* : *10* in den Warenkorb.
9. Wechseln Sie zu **[!UICONTROL Checkout]** und verwenden Sie die verfügbaren *100* Belohnungspunkte, wenn Sie dazu aufgefordert werden, und geben Sie die Bestellung auf.
10. Gehen Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Sales]** > **[!UICONTROL Orders]** > **[!UICONTROL Invoice]** und versenden Sie diese Bestellung.
11. Wechseln Sie zu [!UICONTROL Credit Memo] und aktualisieren Sie die *Menge zur Erstattung* auf *8*.
12. Markieren Sie das Kontrollkästchen **[!UICONTROL Refund Reward Points]** und klicken Sie auf **[!UICONTROL Refund offline]**.
13. Versuchen Sie, die anderen beiden verbleibenden Produkte aus der Bestellung mithilfe der [!UICONTROL Credit Memo] zu erstatten.

<u>Erwartete Ergebnisse</u>:

* Der Administrator erstellt [!UICONTROL Credit Memo], um die beiden verbleibenden Produkte zurückzugeben.
* Der Bestellstatus ist *Abgeschlossen*.

<u>Tatsächliche Ergebnisse</u>:

* Es können nicht mehr [!UICONTROL Credit Memo] erstellt werden.
* Der Bestellstatus ist *Geschlossen*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
