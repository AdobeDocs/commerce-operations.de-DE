---
title: 'ACSD-47803: Nicht vorrätige konfigurierbare Produktmuster werden als verfügbar angezeigt'
description: Wenden Sie den ACSD-47803-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem nicht vorrätige konfigurierbare Produktmuster als verfügbar angezeigt werden.
feature: Configuration, Orders, Products
role: Admin
exl-id: c1b80949-65ed-4a44-8be4-25decda32142
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 0%
---
# ACSD-47803: Nicht vorrätige konfigurierbare Produktmuster werden als verfügbar angezeigt

Mit dem Patch ACSD-47803 wird das Problem behoben, dass nicht mehr vorrätige konfigurierbare Produktmuster als verfügbar angezeigt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 installiert ist. Die Patch-ID ist ACSD-47803. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Nicht vorrätige konfigurierbare Produktmuster werden nach Verfügbarkeit angezeigt.

<u>Schritte zur Reproduktion</u>:

>[!NOTE]
>
>Die folgenden Schritte beziehen sich auf Beispieldaten als Beispiel.

1. Wechseln Sie in der [!UICONTROL Commerce]-Admin zu **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Stock Options]** und setzen Sie **[!UICONTROL Display Out of Stock Products]** auf *Ja*.
1. Navigieren Sie erneut vom Administrator zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** und bearbeiten Sie ein konfigurierbares Produkt auf der Seite zur Produktbearbeitung (z. B. die SKU „WB04“, wenn Sie Beispieldaten verwenden):
   * Legen Sie für eine der Konfigurationsvarianten die Menge auf *0* fest (beispielsweise für „WB04-M-Purple„).
1. Öffnen Sie jetzt das konfigurierbare Produkt in der Storefront.
1. Select legt die Produktgröße für die konfigurierbare Variante mit null Lager (d. h. „M„) fest.

<u>Erwartete Ergebnisse</u>:

Die nicht vorrätigen Optionen sind deaktiviert und als [!UICONTROL Out of Stock] gekennzeichnet.

<u>Tatsächliche Ergebnisse</u>:

Alle Farbfelder sind aktiviert, auch das [!UICONTROL Out of Stock].

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
