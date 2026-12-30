---
title: 'ACSD-64113: Fehler in Admin beim Hochladen eines Bildes mit einer Breite, die kleiner ist als die Höhe, über [!DNL Media Gallery]'
description: Wenden Sie den Patch „ACSD-64113“ an, um das Adobe Commerce-Problem zu beheben, bei dem beim Hochladen von Bildern mit einer relativ kleinen Breite im Vergleich zur Höhe (oder umgekehrt) über den [!DNL Media Gallery] Fehler in der Admin-Instanz auftreten.
feature: Page Content, Media, Admin Workspace
role: Admin, Developer
exl-id: aba9d875-1d5d-49c2-8071-ba0ce679d7cd
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
source-wordcount: '319'
ht-degree: 0%
---
# ACSD-64113: Fehler in Admin beim Hochladen eines Bildes mit einer Breite, die kleiner ist als die Höhe, über [!DNL Media Gallery]

Mit dem Patch „ACSD-64113“ wird das Problem behoben, dass beim Hochladen von Bildern mit einer relativ kleinen Breite im Vergleich zur Höhe (oder umgekehrt) über den [!DNL Media Gallery] Fehler in der Administratorinstanz auftreten. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 installiert ist. Die Patch-ID ist ACSD-64113. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Fehler treten in Admins auf, wenn Bilder hochgeladen werden, die im Vergleich zu ihrer Höhe (oder umgekehrt) über den [!DNL Media Gallery] eine relativ geringe Breite aufweisen.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **[!UICONTROL Content]** > **[!UICONTROL Media]** > **[!UICONTROL Media Gallery]** und wählen Sie das Verzeichnis **[!UICONTROL wysiwyg]** aus.
1. Laden Sie das Bild mit einer relativ kleinen Breite im Vergleich zur Höhe hoch (oder umgekehrt).

<u>Erwartete Ergebnisse</u>:

Das Bild wird fehlerfrei hochgeladen.

<u>Tatsächliche Ergebnisse</u>:

1. Die folgende Fehlermeldung wird ausgegeben:

   *Ein technisches Problem mit dem Server hat einen Fehler verursacht. Versuchen Sie erneut, mit Ihrer Arbeit fortzufahren. Wenn das Problem weiterhin besteht, versuchen Sie es später erneut.*
1. `var/log/exception.log` enthält:

   ```yaml
   report.CRITICAL: ValueError: imagecreatetruecolor(): Argument #1 ($width) must be greater than 0 in /home/lib/internal/Magento/Framework/Image/Adapter/Gd2.php:427
   ```

   oder

   ```yaml
   report.CRITICAL: ValueError: imagecreatetruecolor(): Argument #1 ($height) must be greater than 0 in /home/lib/internal/Magento/Framework/Image/Adapter/Gd2.php:427
   ```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
