---
title: 'ACSD-61534: Die Design-Konfiguration kann nicht mit bin/magento config:set festgelegt werden und gesperrte Werte können über die Formularbearbeitung geändert werden'
description: Wenden Sie den Patch ACSD-61534 an, um das Adobe Commerce-Problem zu beheben, bei dem die Design-Konfiguration nicht mit dem Befehl „bin/magento config:set“ festgelegt werden kann und gesperrte Werte durch Formularbearbeitung geändert werden können.
feature: Configuration
role: Admin, Developer
exl-id: 5bba3f05-e017-42b2-8a89-5471afb84ff3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-wordcount: '335'
ht-degree: 0%
---
# ACSD-61534: Die Design-Konfiguration kann nicht mit `bin/magento config:set` festgelegt werden und gesperrte Werte können über die Formularbearbeitung geändert werden

Mit dem Patch „ACSD-61534“ wird das Problem behoben, dass die Design-Konfiguration nicht mit dem Befehl `bin/magento config:set` festgelegt werden kann und gesperrte Werte durch Formularbearbeitung geändert werden können. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 installiert ist. Die Patch-ID ist ACSD-61534. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Design-Konfiguration kann nicht mit dem Befehl `bin/magento config:set` festgelegt werden. Gesperrte Werte können durch Formularbearbeitung geändert werden. Mit diesem Patch können gesperrte Werte, die vom Befehlszeilen-Tool (Command Line Tool, CLI) mit `--lock-env` oder `--lock-conf` festgelegt wurden, nicht aktualisiert werden.

<u>Schritte zur Reproduktion</u>:

1. Sperren Sie einen Konfigurationswert mithilfe einer Cloud-Umgebungsvariablen, z. B. `CONFIG_WEBSITESBASEDESIGNHEAD_INCLUDES`.
1. Zum Bedienfeld *[!UICONTROL Admin]* gehen.
1. Navigieren Sie zu **[!UICONTROL Content]** > **[!UICONTROL Design]** > **[!UICONTROL Configuration]**.
1. Klicken Sie auf **[!UICONTROL Edit]** neben **[!UICONTROL Global/Main website]** in der zweiten Zeile.
1. Design für eine Store-Ansicht bearbeiten.
1. Öffnen Sie die HTML-Kopfzeile.
1. Aktivieren Sie das deaktivierte Feld **[!UICONTROL Scripts and Style Sheets]** mithilfe von Entwickler-Tools.
1. Ändern Sie den Wert und speichern Sie ihn.

<u>Erwartete Ergebnisse</u>:

Ein gesperrter Wert kann nicht gespeichert werden.

<u>Tatsächliche Ergebnisse</u>:

Tabelle `core_config_data` enthält einen aktualisierten Wert für `design/head/includes`.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
