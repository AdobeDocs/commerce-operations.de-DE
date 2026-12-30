---
title: 'ACSD-64732: Controller von Drittanbietern werden nicht korrekt mit Kundensegmenten zwischengespeichert'
description: Wenden Sie den Patch ACSD-64732 an, um das Adobe Commerce-Problem zu beheben, bei dem Controller von Drittanbietern nicht korrekt mit Kundensegmenten zwischengespeichert werden.
feature: Cache
role: Admin, Developer
exl-id: 378e5a96-06dd-4796-9e45-a67cf539fcce
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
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
source-wordcount: '256'
ht-degree: 0%
---
# ACSD-64732: Controller von Drittanbietern werden nicht korrekt mit Kundensegmenten zwischengespeichert

Mit dem Patch ACSD-64732 wird das Problem behoben, dass die Controller von Drittanbietern nicht korrekt mit Kundensegmenten zwischengespeichert werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.62 installiert ist. Die Patch-ID ist ACSD-64732. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Controller von Drittanbietern werden nicht korrekt mit Kundensegmenten zwischengespeichert.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zum benutzerdefinierten Controller (/catalog/category/variation).
1. Wechseln Sie zur Registerkarte **[!UICONTROL Network]** und überprüfen Sie den Wert von **[!DNL X-Magento-Vary]**.

<u>Erwartete Ergebnisse</u>:

Der Wert für **[!UICONTROL X-Magento-Vary]** sollte für den benutzerdefinierten Controller gleich sein.

<u>Tatsächliche Ergebnisse</u>:

Der Wert von **[!UICONTROL X-Magento-Vary]** ist anders, was zu Cache-Fehlern führt. Dies bedeutet, dass der zuvor generierte Cache beim Besuch des benutzerdefinierten Controllers nicht verwendet werden kann.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: Upgrades und Patches > Anwenden von Patches im Handbuch zu Commerce in Cloud-Infrastruktur .

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
