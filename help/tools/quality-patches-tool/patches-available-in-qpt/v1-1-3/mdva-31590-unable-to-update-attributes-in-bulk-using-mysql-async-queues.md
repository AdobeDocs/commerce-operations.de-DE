---
title: 'MDVA-31590: Attribute können nicht stapelweise über asynchrone MySQL-Warteschlangen aktualisiert werden'
description: Der Patch MDVA-31590 löst das Problem, dass die Benutzer Attribute nicht stapelweise über asynchrone MySQL-Warteschlangen aktualisieren können. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.3 installiert ist. Die Patch-ID lautet MDVA-31590. Beachten Sie, dass das Problem in Adobe Commerce 2.4.2 behoben wurde.
feature: Attributes, Services
role: Admin
exl-id: f8d1c3bd-e995-41ef-89e1-93eec6e8b1f1
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '538'
ht-degree: 0%
---
# MDVA-31590: Attribute können nicht stapelweise über asynchrone MySQL-Warteschlangen aktualisiert werden

Der Patch MDVA-31590 löst das Problem, dass die Benutzer Attribute nicht stapelweise über asynchrone MySQL-Warteschlangen aktualisieren können. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.3 installiert ist. Die Patch-ID lautet MDVA-31590. Beachten Sie, dass das Problem in Adobe Commerce 2.4.2 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0-2.4.1-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Benutzer können Attribute nicht stapelweise mithilfe von MySQL asynchron aktualisieren.

<u>Schritte zur Reproduktion</u>:

1. Führen Sie im Produktraster im Backend eine Massenaktion durch, um Attributwerte für einige Produkte zu aktualisieren.
   * Überprüfen Sie Produkte und wählen Sie **Attribute aktualisieren** aus dem Dropdown-Menü „Aktionen“.
1. Legen Sie Werte für die erforderlichen Attribute fest und weisen Sie Produkte Websites zu und speichern Sie sie.
1. Nachdem die Seite neu geladen wurde, wird eine Meldung wie die folgende angezeigt:
   *Aufgabe „Attribute für N ausgewählte Produkte aktualisieren“: Für ein Update wurde(n) 1 Element(e) geplant.*
1. Warten Sie einige Sekunden und laden Sie die Backend-Seite neu.

<u>Erwartete Ergebnisse</u>:

1. Auf der Seite wird eine Meldung über eine erfolgreiche Aktualisierung angezeigt wie: *1 Element(e) wurde(n) erfolgreich aktualisiert.*
1. Attributwerte für zugehörige Produkte werden aktualisiert.
1. In der DB werden neue Datensätze sowohl in der Tabelle `magento_bulk` als auch in der Tabelle `magento_operation` erstellt (Vorgänge, die sich auf die Massen beziehen).
1. Neue Datensätze werden in der Tabelle `queue_message` erstellt (in Bezug auf die Warteschlangen `product_action_attribute.update` und/oder `product_action_attribute.website.update`).
1. `queue_message_status` Tabelle hat Datensätze mit Status „4“.
1. Es gibt KEINE Fehler in `system.log`.

<u>Tatsächliche Ergebnisse</u>:

1. Auf der Seite wird weiterhin eine Meldung wie die folgende angezeigt:
   *Aufgabe „Attribute für N ausgewählte Produkte aktualisieren“: Für ein Update wurde(n) 1 Element(e) geplant.*
1. Attributwerte für die Produkte werden aktualisiert.
1. In der Tabelle `message_bulk` wird ein neuer Datensatz erstellt, aber es gibt keine verknüpften Datensätze in der Tabelle `magento_operation`.
1. Neue Datensätze werden in den Tabellen `queue_message` und `queue_message_status` erstellt.
1. Tabelle `queue_message_status` hat Datensatz mit Fehlerstatus (Statuswert „6„).
1. `system.log` enthält Fehler ähnlich dem folgenden:

   ```sql
   *main.CRITICAL: Message has been rejected: SQLSTATE[23000]: Integrity constraint violation: 1048 Column 'operation_key' cannot be null, query was: INSERT INTO {{magento_operation}} ({{id}}, {{bulk_uuid}}, {{topic_name}}, {{serialized_data}}, {{result_serialized_data}}, {{status}}, {{error_code}}, {{result_message}}, {{operation_key}}) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?) [] []*
   ```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie im Abschnitt [Patches, die in QPT](https://support.magento.com/hc/en-us/sections/360010506631-Patches-available-in-MQP-tool-) verfügbar sind.
