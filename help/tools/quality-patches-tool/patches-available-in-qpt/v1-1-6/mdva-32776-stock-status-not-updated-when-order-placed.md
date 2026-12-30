---
title: 'MDVA-32776: Bestandsstatus nicht mit Auftragserteilung aktualisiert'
description: Der MDVA-32776 Patch behebt das Problem, dass der Lagerstatus nicht aktualisiert wird, wenn eine Bestellung aufgegeben, aber nicht versendet wird. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.6 installiert ist. Die Patch-ID lautet MDVA-32776. Beachten Sie, dass das Problem in Adobe Commerce 2.4.2 behoben wurde.
feature: Orders
role: Admin
exl-id: 6f872c72-c96f-4c23-b6df-44e3da3a81c2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '452'
ht-degree: 0%
---
# MDVA-32776: Bestandsstatus nicht mit Auftragserteilung aktualisiert

Der MDVA-32776 Patch behebt das Problem, dass der Lagerstatus nicht aktualisiert wird, wenn eine Bestellung aufgegeben, aber nicht versendet wird. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.6 installiert ist. Die Patch-ID lautet MDVA-32776. Beachten Sie, dass das Problem in Adobe Commerce 2.4.2 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.1-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Lagerstatus wird beim Aufgeben einer Bestellung, aber nicht beim Versand nicht aktualisiert.

<u>Voraussetzungen</u>:

1. Das Inventar-Modul ist installiert.
1. Nicht vorrätige Produkte anzeigen ist auf *Ja* eingestellt.

   Zum Festlegen navigieren Sie zu **Stores** > **Konfiguration** > **Katalog** > **Inventar** > **Nicht vorrätige Produkte anzeigen** = *Ja*.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie zwei einfache Produkte mit Menge = 11 und 22.
1. Erstellen Sie ein gruppiertes Produkt mit den einfachen Produkten, die in Schritt 1 erstellt wurden.
1. Fügen Sie gruppierte Produkte zum Warenkorb hinzu, indem Sie eine der Produktmengen auf 11 setzen und das andere einfache Produkt auslaufen lassen.
1. Schließen Sie die Kasse ab und geben Sie die Bestellung auf.

<u>Erwartete Ergebnisse</u>:

Gruppierte Produkte zeigen `out-of-stock` Beschriftungen an, wenn zugeordnete einfache Produkte nicht mehr vorrätig sind.

<u>Tatsächliche Ergebnisse</u>:

1. Das einfache Produkt mit Menge = 11 ist nicht vorrätig.
1. Das gruppierte Produkt zeigt keine *nicht vorrätige*-Nachricht für das Produkt mit der Menge = 11 an. Wenn Sie dieses Produkt jedoch zum Warenkorb hinzufügen, erhalten Sie einen *nicht vorrätigen* Fehler.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie im Abschnitt [Patches, die in QPT](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) verfügbar sind.
