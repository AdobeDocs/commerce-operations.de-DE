---
title: 'MDVA-42326: Kunden erhalten nach Sitzungs-Timeout einen Fehler beim Auschecken'
description: Der Patch MDVA-42326 löst das Problem, dass Kunden nach dem Sitzungs-Timeout einen Fehler beim Checkout erhalten, auch wenn der persistente Warenkorb aktiviert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.8 installiert ist. Die Patch-ID lautet MDVA-42326. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.
feature: Checkout, Orders
role: Admin
exl-id: f9ef6778-298b-4ff9-9c4b-b3f47bb04b67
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 0%
---
# MDVA-42326: Kunden erhalten nach Sitzungs-Timeout einen Fehler beim Auschecken

Der Patch MDVA-42326 löst das Problem, dass Kunden nach dem Sitzungs-Timeout einen Fehler beim Checkout erhalten, auch wenn der persistente Warenkorb aktiviert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.8 installiert ist. Die Patch-ID lautet MDVA-42326. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.6 - 2.3.7-p2, 2.4.1 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Kunden erhalten nach der Sitzungs-Zeitüberschreitung einen Fehler beim Auschecken, auch wenn der persistente Warenkorb aktiviert ist.

<u>Voraussetzungen</u>:

1. Wechseln Sie zu **Konfiguration** > **Allgemein** > **Web** > **Standard-Cookie-Einstellungen** > **Cookie-Lebensdauer** und setzen Sie sie auf **120**.
1. Gehen Sie zu **Konfiguration** > **Kunden** > **Kundenkonfiguration** > **Online-Kundenoptionen** und setzen Sie beide Werte auf **2**.
1. Wechseln Sie zu **Konfiguration** > **Kunden** > **Beständiger Warenkorb** und setzen Sie ihn auf **Aktivieren**.
1. Wechseln Sie zu **Konfiguration** > **Verkauf** > **Zahlungsmethoden** und deaktivieren Sie alle Zahlungsmethoden mit Ausnahme von **Scheck-/Zahlungsanweisung** (sollte aktiviert sein).

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Kunde an und fügen Sie einige Produkte zum Warenkorb hinzu.
1. Überprüfen Sie den Warenkorb.
1. Warten Sie zwei Minuten (in der Voraussetzung festgelegt). Die Sitzung sollte eine Zeitüberschreitung aufweisen.
1. Klicken Sie auf **Zur Kasse** gehen und die Seite nicht aktualisieren.
1. Checken Sie als Gast aus, geben Sie die Lieferadresse ein und wählen Sie eine Versandart.
1. Klicken Sie auf **Weiter**.
1. Klicken Sie auf der Seite **Überprüfen und Zahlungen** auf **Bestellung aufgeben**. Da nur eine Zahlungsmethode zulässig ist, sollte der Kunde die Bestellung aufgeben können, ohne die Zahlungsmethode auszuwählen.

<u>Erwartete Ergebnisse</u>:

Der Kunde sollte in der Lage sein, die Bestellung aufzugeben.

<u>Tatsächliche Ergebnisse</u>:

Der Kunde erhält folgenden Fehler: *Fehlgeschlagene Adressvalidierung: E-Mail hat ein falsches Format*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
