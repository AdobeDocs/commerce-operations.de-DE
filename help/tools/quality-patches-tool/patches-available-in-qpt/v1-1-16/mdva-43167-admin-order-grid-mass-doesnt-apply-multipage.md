---
title: 'MDVA-43167: Die Massenaktion „Admin Order Grid“ gilt nicht für mehrseitige'
description: Mit dem Patch MDVA-43167 wird das Problem behoben, dass die Massenaktion „Auftragsraster“ für mehrere Seiten nicht anwendbar ist, wenn der Administrator alle Bestellungen auswählt. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.16 installiert ist. Die Patch-ID lautet MDVA-43167. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.
feature: Admin Workspace, Orders
role: Admin
exl-id: 992f8a90-300e-41aa-b03d-b8a647dddd51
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
source-wordcount: '386'
ht-degree: 0%
---
# MDVA-43167: Die Massenaktion „Admin Order Grid“ gilt nicht für mehrseitige

Mit dem Patch MDVA-43167 wird das Problem behoben, dass die Massenaktion „Auftragsraster“ für mehrere Seiten nicht anwendbar ist, wenn der Administrator alle Bestellungen auswählt. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.16 installiert ist. Die Patch-ID lautet MDVA-43167. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Massenaktion „Admin-Auftragsraster“ gilt nicht für mehrseitige Bestellungen, wenn der Admin-Benutzer alle Bestellungen auswählt.

<u>Schritte zur Reproduktion</u>:

1. Kaufe jedes Produkt dreimal, um drei Bestellungen zu erstellen.
1. Navigieren Sie zum **Auftragsraster**.
1. Ändern Sie die Paginierung in einen benutzerdefinierten Wert von 2.
1. Alle Select.
1. Select **Massenaktion für die Aufbewahrung**.

<u>Erwartete Ergebnisse</u>:

Alle drei Bestellungen werden zurückgestellt.

<u>Tatsächliche Ergebnisse</u>:

Nur die beiden sichtbaren Bestellungen werden zurückgestellt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
