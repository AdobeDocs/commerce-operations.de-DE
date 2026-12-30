---
title: 'MDVA-38827: Kunden erhalten Bestellversandfehler per E-Mail'
description: 'Mit dem Patch MDVA-38827 wird das Problem behoben, dass Kunden eine E-Mail mit einer Bestellsendung erhalten, die die folgende Fehlermeldung enthält: *Es tut uns leid, bei der Erstellung dieses Inhalts ist ein Fehler aufgetreten*. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.0 installiert ist. Die Patch-ID lautet MDVA-38827. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.'
feature: Communications, Marketing Tools, Orders, Shipping/Delivery
role: Admin
exl-id: ab522c9c-2983-4c2f-b341-4487bdbee34d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '513'
ht-degree: 0%
---
# MDVA-38827: Kunden erhalten Bestellversandfehler per E-Mail

Der Patch MDVA-38827 behebt das Problem, dass Kunden eine E-Mail mit einer Bestellsendung erhalten, die die folgende Fehlermeldung enthält: *Beim Generieren dieses Inhalts ist leider ein Fehler aufgetreten*. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.0 installiert ist. Die Patch-ID lautet MDVA-38827. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.4 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce auf Cloud-Infrastruktur 2.4.2-p1

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.3.3-p1 - 2.4.2-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Wenn die Option Kunden per E-Mail benachrichtigen für den Versand ausgewählt ist, erhalten Kunden eine E-Mail mit der folgenden Fehlermeldung: *Beim Generieren dieses Inhalts ist leider ein Fehler aufgetreten*.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **Marketing** > **Kommunikation** > **E-Mail-Vorlagen** und wählen Sie **Neue Vorlage hinzufügen**.
   * Select **Magento-Verkäufe** > **Neue Lieferung**.
   * Klicken Sie auf **Vorlage laden**.
   * Fügen Sie einen Vorlagennamen hinzu (z. B. „Core-Versandvorlage„) und klicken Sie auf **Speichern**.
1. Wechseln Sie zu **Store** > Einstellungen > **Konfiguration** > **Verkauf** > **Verkaufs-E-Mail**:
   * **Versandkommentare aktivieren**.
   * Select **Core-Versandvorlage** (siehe den Teil „Vorlagennamen hinzufügen“ in Schritt 1) unter Versandkommentar-E-Mail-Vorlage und Versandkommentar-E-Mail-Vorlage für Gäste.
1. Bestellung aufgeben. Gehen Sie zum Admin-Bedienfeld > **Verkauf** > **Bestellung**, klicken Sie auf **Anzeigen** und versenden Sie dann die Bestellung.
1. Der Bestellstatus ändert sich von „Ausstehend“ in „Verarbeitung läuft“.
1. Klicken Sie im linken Seitenleistenmenü auf **Sendungen** und dann auf **Anzeigen**, um die Bestellung anzuzeigen.
1. Fügen Sie im **Kommentartext** unter **Versandverlauf** einen Kommentar ein und aktivieren Sie das Kontrollkästchen **Kunden per E-Mail benachrichtigen**.
1. Klicken Sie auf **Kommentar übermitteln**.

<u>Erwartete Ergebnisse</u>:

Verkaufs-E-Mail mit Versandkommentaren wird generiert.

<u>Tatsächliche Ergebnisse</u>:

In der E-Mail wird die folgende Fehlermeldung empfangen: *Beim Generieren dieses Inhalts ist leider ein Fehler aufgetreten.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
