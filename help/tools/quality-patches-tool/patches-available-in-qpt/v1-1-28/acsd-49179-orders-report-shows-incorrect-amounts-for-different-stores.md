---
title: 'ACSD-49179: Der Bericht „Bestellungen“ zeigt falsche Beträge für verschiedene Geschäfte an.'
description: Wenden Sie den Patch ACSD-49179 an, um das Adobe Commerce-Problem zu beheben, bei dem im Bestellbericht falsche Beträge angezeigt werden, wenn für verschiedene Stores unterschiedliche Währungen verwendet werden.
feature: Admin Workspace, Orders
role: Admin
exl-id: b10653ef-c4b1-40df-8bfe-7da755db621b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '460'
ht-degree: 5%
---
# ACSD-49179: Der Bericht „Bestellungen“ zeigt falsche Beträge für verschiedene Geschäfte an

Der Patch ACSD-49179 behebt das Problem, dass der Bestellbericht falsche Beträge anzeigt, wenn verschiedene Währungen für verschiedene Geschäfte verwendet werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.28 installiert ist. Die Patch-ID ist ACSD-49179. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Im Bestellbericht werden falsche Beträge angezeigt, wenn für verschiedene Geschäfte unterschiedliche Währungen verwendet werden.

<u>Schritte zur Reproduktion</u>:

1. Gehen Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Config]** > **[!UICONTROL Catalog]** > **[!UICONTROL Price]** und setzen Sie [!UICONTROL Catalog Price Scope] = [!UICONTROL Website].
1. Erstellen Sie eine zusätzliche Website-, Store- und Store-Ansicht.
1. Gehen Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Config]** > **[!UICONTROL General]** > **[!UICONTROL Currency Setup]** > **[!UICONTROL Currency Options]** und legen Sie Folgendes fest:
   * Standardkonfiguration:
     * Basiswährung: USD
     * Standardanzeigewährung: USD
     * Zulässige Währungen: EUR, USD und THB (Thailändischer Baht)
   * Haupt-Website:
     * Basiswährung: EUR
     * Standardanzeigewährung: EUR
     * Zulässige Währungen: EUR
   * Zusätzliche neue Website:
     * Basiswährung: THB (Thai Baht)
     * Standardanzeigewährung: THB (Thai Baht)
     * Zulässige Währungen: THB (Thai Baht)
1. Wechseln Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Currency]** > **[!UICONTROL Currency Rates]** und legen Sie die leeren Konversionsraten für den THB fest (legen Sie Raten auf 1.0000 fest).
1. Erstellen Sie ein Produkt, weisen Sie es beiden Websites zu, und geben Sie eine Bestellung mit diesem Produkt auf der zuvor erstellten zusätzlichen Website auf.
1. Stellen Sie sicher, dass sich die Bestellung im Status *Verarbeitung läuft* (Rechnung wird erstellt) befindet.
1. Navigieren Sie im Backend zu **[!UICONTROL Reports]** > **[!UICONTROL Sales]** > **[!UICONTROL Orders]**.
1. Klicken Sie auf die Warnung **[!UICONTROL Yellow]**, um die Statistiken zu aktualisieren.
1. Legen Sie den Umfang des Berichts auf der zuvor erstellten zusätzlichen Website fest und stellen Sie den Filter wie folgt ein:
   * [!UICONTROL Date Used]: [!UICONTROL Created]
   * [!UICONTROL Period]: [!UICONTROL Day]
   * [!UICONTROL From and To]: Der Tag, an dem die Testbestellung aufgegeben wurde
   * [!UICONTROL Order Status]: [!UICONTROL Any]
   * [!UICONTROL Empty rows]: [!UICONTROL No]
   * [!UICONTROL Show Actual Values]: [!UICONTROL No]

<u>Erwartete Ergebnisse</u>:

Verkaufssumme zeigt den korrekten Betrag an, der in die Währung der Website umgerechnet wird.

<u>Tatsächliche Ergebnisse</u>:

Die Summe ist null.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
