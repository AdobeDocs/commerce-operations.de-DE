---
title: 'MDVA-44887: Fehler „Nicht erfasste SyntaxError: Unerwartete Token-Konstante“ im Admin-Bedienfeld'
description: 'Der Patch MDVA-44887 behebt das Problem, dass der Admin-Benutzer auf keine Menüoption klicken kann. Der Fehler *Nicht erfasster Syntaxfehler: Unerwartete Tokenanzahl* wird im Admin-Bedienfeld angezeigt. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.15 installiert ist. Die Patch-ID lautet MDVA-44887. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.'
feature: Admin Workspace, Orders
role: Admin
exl-id: d8cc03c3-35a0-4f00-8ec3-1ba3e100f7ca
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
source-wordcount: '396'
ht-degree: 0%
---
# MDVA-44887: Fehler „Nicht erfasste SyntaxError: Unerwartete Token-Konstante“ im Admin-Bedienfeld

Der Patch MDVA-44887 behebt das Problem, dass der Admin-Benutzer auf keine Menüoption klicken kann. Der Fehler *Nicht abgefangene SyntaxError: Unerwarteter Token-Konstanten* wird im Admin-Bedienfeld angezeigt. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.15 installiert ist. Die Patch-ID lautet MDVA-44887. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Administrator kann auf keine Menüoption klicken. Der Fehler *Nicht abgefangene SyntaxError: Unerwarteter Token-Konstanten* wird im Admin-Bedienfeld angezeigt.

<u>Schritte zur Reproduktion</u>:

1. JS-Bundle aktivieren.
1. Minimieren Sie die JS-Dateien.
1. Melden Sie sich beim Commerce Admin Panel an.

<u>Erwartete Ergebnisse</u>:

Der Administrator kann auf keine Menüoption klicken. In der Browser-Konsole ist ein Fehler aufgetreten: *Nicht erfasster Syntaxfehler: Unerwartete Token-Konstante*.

<u>Tatsächliche Ergebnisse</u>:

Admins können auf das Admin-Bedienfeld zugreifen.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
