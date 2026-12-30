---
title: 'ACSD-65100: Das Entfernen der Werte [!UICONTROL Maximum Width] und [!UICONTROL Maximum Height] in der Konfiguration [!UICONTROL Media Gallery Image Optimization] verursacht einen Fehler'
description: Wenden Sie den Patch ACSD-65100 an, um das Adobe Commerce-Problem zu beheben, bei dem das Entfernen der [!UICONTROL Maximum Width]- und [!UICONTROL Maximum Height]-Werte in der [!UICONTROL Media Gallery Image Optimization]-Konfiguration einen Fehler während des Bildoptimierungsprozesses verursacht.
feature: Media
role: Admin, Developer
exl-id: 86197602-19a1-41c2-b129-1f695f303ce5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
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
source-wordcount: '286'
ht-degree: 0%
---
# ACSD-65100: Das Entfernen der Werte [!UICONTROL Maximum Width] und [!UICONTROL Maximum Height] in der Konfiguration [!UICONTROL Media Gallery Image Optimization] verursacht einen Fehler

Der Patch „ACSD-65100“ behebt das Problem, dass das Entfernen der Werte **[!UICONTROL Maximum Width]** und **[!UICONTROL Maximum Height]** in der Konfiguration **[!UICONTROL Media Gallery Image Optimization]** einen Fehler während des Bildoptimierungsprozesses verursacht. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 installiert ist. Die Patch-ID ist ACSD-65100. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-P5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Während des Bildoptimierungsprozesses tritt ein Fehler auf, wenn die Werte für **[!UICONTROL Maximum Width]** und **[!UICONTROL Maximum Height]** in der Konfiguration **[!UICONTROL Media Gallery Image Optimization]** entfernt werden.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL Advanced]** > **[!UICONTROL System]** > **[!UICONTROL Media Gallery Image Optimization]**.
1. Die Werte für **[!UICONTROL Maximum Width]** und **[!UICONTROL Maximum Height]** entfernen.
1. Bereinigen Sie den Konfigurations-Cache.
1. Navigieren Sie zu **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]**.
1. Öffnen Sie eine beliebige Seite zur Bearbeitung.
1. Im Inhaltsbereich:
   1. Select **[!UICONTROL Add Layout]** > **[!UICONTROL Row]**.
   1. Select **[!UICONTROL Add Elements]** > **[!UICONTROL Text]**.
   1. Klicken Sie im WYSIWYG-Editor auf **[!UICONTROL Add Image]**.
   1. Laden Sie ein Bild hoch und wählen Sie **[!UICONTROL Add Selected]**.
1. Datei `var/log/exception.log` überprüfen.

<u>Erwartete Ergebnisse</u>:

Keine Fehler.

<u>Tatsächliche Ergebnisse</u>:

Es wird ein Fehler ähnlich dem folgenden protokolliert:

```text
report.ERROR: InvalidArgumentException: Invalid image dimensions. in /var/www/html/vendor/magento/framework/Image/Adapter/AbstractAdapter.php:630
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
