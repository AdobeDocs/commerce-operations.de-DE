---
title: 'ACP2E-3767: Option „Letztes Bundle“ wird nach dem Speichern eines Bundle-Produkts erneut angezeigt'
description: Wenden Sie den ACP2E-3767-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die letzte Bundle-Option in einem Bundle-Produkt nicht entfernt werden konnte.
feature: Products, Catalog Management
role: Admin, Developer
type: Troubleshooting
exl-id: 8c0645e3-47ab-4604-a9db-b070c3779e78
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '295'
ht-degree: 0%
---
# ACP2E-3767: Option „Letztes Bundle“ wird nach dem Speichern eines Bundle-Produkts erneut angezeigt

Mit dem Patch ACP2E-3767 wird das Problem behoben, dass die letzte Bundle-Option nach dem Speichern des Bundle-Produkts erneut angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID lautet ACP2E-3767. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die letzte Bundle-Option in einem Bundle-Produkt kann nicht entfernt werden.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > **[!UICONTROL Add Product]**.
1. Select **[!UICONTROL Simple Product]** aus dem Dropdown-Menü.
1. Erforderliche Daten eingeben und speichern.
1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > **[!UICONTROL Add Product]**.
1. Select **[!UICONTROL Bundle Product]** aus dem Dropdown-Menü.
1. Erforderliche Daten eingeben.
1. Klicken Sie unter „Bundle-Elemente“ auf **[!UICONTROL Add Option]**.
1. Fügen Sie der neuen Option einen Titel hinzu und klicken Sie dann auf **[!UICONTROL Add Products to Option]**.
1. Select das zuvor erstellte einfache Produkt, dann **[!UICONTROL Add Selected Products]**.
1. Paket-Produkt speichern.
1. Entfernen Sie die Bundle-Option und speichern Sie sie.

<u>Erwartete Ergebnisse</u>:

1. Die Bundle-Option wurde erfolgreich entfernt.
1. Wenn das Entfernen nicht zulässig ist, wird eine Meldung angezeigt.

<u>Tatsächliche Ergebnisse</u>:

1. Die Bundle-Option bleibt aktiv.
1. Es wird kein Fehler oder keine Benachrichtigung angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
