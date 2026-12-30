---
title: 'MDVA-42645: Der Administrator kann keine Prämienpunkte für Gutschriften für ein deaktiviertes Geschäft zurückerstatten'
description: Der MDVA-42645 Patch löst das Problem, dass der Administrator Prämienpunkte nicht zurückerstatten kann, wenn die Funktion „Gutschrift speichern“ deaktiviert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.12 installiert ist. Die Patch-ID lautet MDVA-42645. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.
feature: Admin Workspace, Orders, Rewards, Returns
role: Admin
exl-id: 8053fcc7-d30c-424a-9494-df6e8630b095
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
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
source-wordcount: '455'
ht-degree: 0%
---
# MDVA-42645: Der Administrator kann keine Prämienpunkte für Gutschriften für ein deaktiviertes Geschäft zurückerstatten

Der MDVA-42645 Patch löst das Problem, dass der Administrator Prämienpunkte nicht zurückerstatten kann, wenn die Funktion „Gutschrift speichern“ deaktiviert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.12 installiert ist. Die Patch-ID lautet MDVA-42645. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Administrator kann Prämienpunkte nicht zurückerstatten, wenn die Funktion „Gutschrift speichern“ deaktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt.
1. Erstellen Sie ein neues Kundenkonto und fügen Sie einige Prämienpunkte hinzu.
1. Deaktivieren Sie die Funktion „Store-Guthaben“, indem Sie zu **Store** > Einstellungen > **Konfiguration** > **Kunde** > **Kundenkonfiguration** > **Store-Guthabenoptionen** wechseln.
1. Melden Sie sich als Kunde an, dem die Prämienpunkte zugewiesen werden.
1. Fügen Sie ein Produkt zum Warenkorb hinzu und navigieren Sie zur Kasse.
1. Verwenden Sie die Belohnungspunkte im Zahlungsbereich und geben Sie die Bestellung auf.
1. Öffnen Sie die Bestellung im Administrator und fakturieren Sie die Bestellung.
1. Klicken Sie auf den Link **Gutschrift**, um eine neue Gutschrift zu erstellen.
1. Markieren Sie unten die Option „Prämienpunkte zurückerstatten“ und klicken Sie auf die Schaltfläche **Offline zurückerstatten**.

<u>Erwartete Ergebnisse</u>:

* Die Gutschrift wurde erfolgreich erstellt.
* Die Prämienpunkte werden erfolgreich zurückerstattet.

<u>Tatsächliche Ergebnisse</u>:

Es wird folgende Fehlermeldung angezeigt: *Es kann nicht mehr Speichergutschrift als der Bestellbetrag verwendet werden.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
