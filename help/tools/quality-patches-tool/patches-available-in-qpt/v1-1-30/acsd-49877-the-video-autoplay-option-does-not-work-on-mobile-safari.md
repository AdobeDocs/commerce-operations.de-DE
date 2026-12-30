---
title: 'ACSD-49877: Die automatische Videowiedergabe funktioniert auf dem Mobilgerät [!DNL Safari] nicht'
description: Wenden Sie den Patch ACSD-49877 an, um das Adobe Commerce-Problem zu beheben, bei dem die Option für die automatische Videowiedergabe auf Mobilgeräten [!DNL Safari] nicht funktioniert, wenn das Video direkt mit einer Remote-Videodatei verknüpft ist.
feature: CMS
role: Admin
exl-id: aa2557e2-4bed-4004-b9bc-36c59f1e9cdc
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 0%
---
# ACSD-49877: Die automatische Videowiedergabe funktioniert auf dem Mobilgerät [!DNL Safari] nicht

Mit dem ACSD-49877 wird das Problem behoben, dass die Option zur automatischen Wiedergabe auf Mobilgerät [!DNL Safari] nicht funktioniert, wenn das Video direkt mit einer Remote-Videodatei verknüpft ist. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 installiert ist. Die Patch-ID ist ACSD-49877. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die automatische Videowiedergabe funktioniert auf Mobilgeräten [!DNL Safari] nicht, wenn das Video direkt mit einer Remote-Videodatei und nicht mit einem Streaming-Service verknüpft ist.

<u>Voraussetzungen</u>:
[!DNL Page Builder] Module sind installiert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine neue CMS-Seite und bearbeiten Sie **[!UICONTROL Content Value]** mit [!DNL Page Builder].
1. Fügen Sie ein *tab*-Element zum Inhalt hinzu und fügen Sie ein *Videoelement* innerhalb der *tab* hinzu.
1. Klicken Sie jetzt auf die Zahnradschaltfläche, um das *Videoelement* zu bearbeiten.
1. Fügen Sie dem Feld [!UICONTROL Video URL] einen Link zu einer MP4-Videodatei hinzu.
1. Markieren Sie das Feld **[!UICONTROL Autoplay]** als *Ja*.
1. Klicken Sie auf **[!UICONTROL Save]**.
1. Öffnen Sie die kürzlich erstellte Seite auf [!DNL Safari] mit einer iPhone.

<u>Erwartete Ergebnisse</u>

Die Option zur automatischen Wiedergabe funktioniert bei [!DNL Safari] unter Verwendung einer iPhone.

<u>Tatsächliche Ergebnisse</u>

Die Option zur automatischen Wiedergabe funktioniert nicht bei [!DNL Safari] mit einer iPhone.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
