---
title: 'ACSD-62689: Kategorien können in [!UICONTROL Related Product Rules] und Widgets nach Tiefe 4 nicht mehr hinzugefügt werden'
description: Wenden Sie den Patch „ACSD-62689“ an, um das Adobe Commerce-Problem zu beheben, bei dem ein Kunde nach der Verschachtelung der vierten Tiefe keine Kategorien in [!UICONTROL Related Product Rules] und Widgets hinzufügen kann.
feature: Categories
role: Admin, Developer
exl-id: 2506744a-01c8-462b-9a27-cd0bdb5664f9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '340'
ht-degree: 0%
---
# ACSD-62689: Kategorien können in *[!UICONTROL Related Product Rules]* und Widgets nach Tiefe 4 nicht mehr hinzugefügt werden

>[!NOTE]
>
>Dieser Patch wurde durch [ACP2E-3689](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-61/acp2e-3689-issues-with-category-tree-display-reflect-anchor-non-anchor-relationships.md) ersetzt.

Mit dem Patch „ACSD-62689“ wird das Problem behoben, dass ein Kunde nach der Verschachtelung der Tiefe vier keine Kategorien in *[!UICONTROL Related Product Rules]* und Widgets hinzufügen kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 installiert ist. Die Patch-ID ist ACSD-62689. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Eine Kundin oder ein Kunde kann nach der Verschachtelung mit Tiefe vier keine Kategorien in *[!UICONTROL Related Product Rules]* und Widgets hinzufügen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie zwei Kategorien mit den Namen *[!UICONTROL Anchor]* und *[!UICONTROL Non-Anchor]* unter der Standard-Stammkategorie.
   * Stellen Sie sicher, dass das Flag *[!UICONTROL Is Anchor]* für die Kategorie *[!UICONTROL Non-Anchor]* deaktiviert ist.
1. Wechseln Sie zu **[!UICONTROL Content]** > **[!UICONTROL Widgets]** und erstellen Sie ein Widget.
1. Wählen Sie unter *[!UICONTROL Layout Updates]* **[!UICONTROL Non-Anchor Categories]** im Feld *[!UICONTROL Display on]* aus.
1. Klicken Sie auf **[!UICONTROL Specific Categories]**.
1. Klicken Sie auf das Symbol für die Kategorieauswahl.
1. Erweitern Sie die Stammkategorie .
1. Überprüfen Sie die Kategorien. Beide sollten deaktiviert und nicht auswählbar sein.
1. Wählen Sie unter *[!UICONTROL Layout Updates]* **[!UICONTROL Anchor Categories]** im Feld *[!UICONTROL Display on]* aus. Führen Sie dann die Schritte 5 und 6 aus.
1. Überprüfen Sie die Kategorien. Beide sollten aktiviert und auswählbar sein.

<u>Erwartete Ergebnisse</u>:

In Schritt 7 sollte nur die Kategorie *[!UICONTROL Non-Anchor]* auswählbar sein. In Schritt 9 sollte die Kategorie *[!UICONTROL Anchor]* auswählbar sein.

<u>Tatsächliche Ergebnisse</u>:

In Schritt 7 können beide Kategorien nicht ausgewählt werden. In Schritt 9 können beide Kategorien ausgewählt werden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.

