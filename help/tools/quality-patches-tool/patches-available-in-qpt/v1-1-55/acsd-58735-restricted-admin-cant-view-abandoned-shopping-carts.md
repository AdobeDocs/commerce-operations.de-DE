---
title: 'ACSD-58735: Ein Admin mit Zugriffsbeschränkung kann keine Transaktionsabbrüche im Kundenkonto für die zugehörige Website anzeigen.'
description: Wenden Sie den Patch ACSD-58735 an, um das Adobe Commerce-Problem zu beheben, bei dem ein eingeschränkter Administrator die abgebrochenen Warenkörbe auf der Seite Kundenkonto in Commerce Admin für eine zugehörige Website nicht anzeigen kann.
feature: Shopping Cart, Admin Workspace, Customers
role: Admin, Developer
exl-id: b5dcc12f-325d-4de5-bae5-ff938ec77b13
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
source-wordcount: '349'
ht-degree: 0%
---
# ACSD-58735: Ein Admin mit Zugriffsbeschränkung kann keine Transaktionsabbrüche im Kundenkonto für die zugehörige Website anzeigen.

Mit dem Patch „ACSD-58735“ wird das Problem behoben, dass ein Admin-Benutzer mit einer eingeschränkten Rolle die Warenkörbe von abgebrochenen Kundinnen und Kunden nicht über die Registerkarte Commerce **[!UICONTROL Admin]** > **[!UICONTROL Reports]** > **[!UICONTROL Abandoned Carts]** > **[!UICONTROL Select Cart]** > **[!UICONTROL Shopping Cart]** anzeigen kann.

Das Problem tritt auf, da beim Anzeigen der Rasteransicht für mehrere Websites die verknüpfte Store-ID nicht angezeigt wird, wenn ein Transaktionsabbruch standardmäßig im Admin-Bedienfeld geladen wird.

Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 installiert ist. Die Patch-ID ist ACSD-58735. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.5.0 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Administratoren mit beschränkten Zugangsrechten können keine Transaktionsabbrüche auf der Seite „Kundenkonto“ im Admin-Bedienfeld anzeigen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Administratorrolle, die nur Zugriff auf eine der Websites hat.
1. Erstellen Sie einen Transaktionsabbruch.
1. Melden Sie sich als Administrator mit vollem Berechtigungsumfang an. Überprüfen Sie **[!UICONTROL Reports]** > **[!UICONTROL Abandoned Carts]** und sehen Sie, ob der Warenkorb angezeigt wird.
1. Überprüfen Sie **[!UICONTROL Reports]** > **[!UICONTROL Abandoned Carts]** als den eingeschränkten Admin-Benutzer.

<u>Erwartete Ergebnisse</u>:

Der Administrator mit Zugriffsbeschränkung kann abgebrochene Warenkörbe für die zugehörige Website sehen.

<u>Tatsächliche Ergebnisse</u>:

Der Administrator mit Zugriffsbeschränkung sieht keine Transaktionsabbrüche für die zugehörige Website.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
