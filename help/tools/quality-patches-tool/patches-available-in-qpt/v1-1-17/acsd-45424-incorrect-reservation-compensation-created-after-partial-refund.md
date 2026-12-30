---
title: 'ACSD-45424: Fehlerhafter Buchungsausgleich nach teilweiser Rückerstattung'
description: Der Patch von ACSD-45424 behebt das Problem, dass nach einer teilweisen Rückerstattung eine falsche Reservierungskompensation erstellt wird. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.17 installiert ist. Die Patch-ID ist ACSD-45424. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.
feature: Orders
role: Admin
exl-id: 94435816-9f4a-40f9-be80-05836ed7781f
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
source-wordcount: '544'
ht-degree: 0%
---
# ACSD-45424: Fehlerhafter Buchungsausgleich nach teilweiser Rückerstattung

Der Patch von ACSD-45424 behebt das Problem, dass nach einer teilweisen Rückerstattung eine falsche Reservierungskompensation erstellt wird. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.17 installiert ist. Die Patch-ID ist ACSD-45424. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.4 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Nach einer teilweisen Rückerstattung wird ein falscher Buchungsausgleich erstellt.

<u>Schritte zur Reproduktion</u>:

1. Versandmethode für den Versand im Geschäft aktivieren.
1. Erstellen Sie drei Inventarquellen und stellen Sie sicher, dass der Abholort in jeder Quelle aktiv ist (Quelle1, Quelle2, Quelle3).
1. Erstellen Sie ein neues Lager und weisen Sie dem neuen Lager die drei Quellen zu.
   * Dieser Bestand sollte der Haupt-Website zugewiesen werden.
1. Erstellen Sie ein einfaches Produkt, P3, und weisen Sie ihm alle Quellen zu.
1. Fügen Sie die folgenden Mengen für die Quellen des einfachen Produkts hinzu und aktivieren Sie Nachbestellungen:
   * Standardquelle - 100
   * Quelle 1 - 0
   * Quelle2 - 10
   * Quelle3 - 0
1. Fügen Sie das einfache Produkt aus dem Frontend zum Warenkorb hinzu und fahren Sie mit dem Versandformular fort.
1. Select „source1“ als Versandort.
1. Füllen Sie die Reihenfolge aus und führen Sie die folgende Abfrage in der Datenbank aus:

   ```sql
   SELECT * FROM inventory_reservation WHERE sku = 'P3';
   ```

   Der Datensatz für die aufgegebene Bestellung wird in der Tabelle `inventory_reservation` angezeigt. Die Menge ist 10, was korrekt ist.
1. Diese Bestellung über das Backend fakturieren.
1. Erstellen Sie jetzt eine Gutschrift für nur ein Produkt. Aktivieren Sie NICHT das Kontrollkästchen *Zurück an Lager*.
1. Führen Sie dieselbe Abfrage aus Schritt 8 aus.

<u>Erwartete Ergebnisse</u>:

Wenn Sie bei der Erstellung der Gutschrift die Option *Zurück an Lager* nicht ausgewählt haben, verfügt die Tabelle `inventory_reservation` nicht über einen Datensatz, der der Gutschrift entspricht.

<u>Tatsächliche Ergebnisse</u>:

Obwohl Sie bei der Erstellung der Gutschrift nicht die Option *Zurück an Lager* ausgewählt haben, wird der Tabelle `inventory_reservation` ein Datensatz mit dem Ereignistyp `creditmemo_created` hinzugefügt. Außerdem hat der in der Tabelle `inventory_reservation` hinzugefügte Gutschriftsdatensatz eine Menge von 10, obwohl Sie die Gutschrift nur für eine Menge erstellt haben.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
