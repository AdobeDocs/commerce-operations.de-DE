---
title: 'ACP2E-3838: [!DNL Page Builder] CORS-Fehler verhindern das Speichern von Änderungen im Admin-Bedienfeld im Produktionsmodus'
description: Wenden Sie den Patch ACP2E-3838 an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL Page Builder] CORS-Fehler das Speichern von Änderungen im Admin-Bedienfeld im Produktionsmodus verhindern.
feature: Page Builder, Page Content, Admin Workspace
role: Admin, Developer
exl-id: 0d590c0e-e21c-4553-a0a3-9332e22796f3
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 0%
---
# ACP2E-3838: [!DNL Page Builder] CORS-Fehler verhindern das Speichern von Änderungen im Admin-Bedienfeld im Produktionsmodus

Mit dem Patch ACP2E-3838 wird das Problem behoben, dass [!DNL Page Builder] CORS-Fehler das Speichern von Änderungen im Admin-Bedienfeld im Produktionsmodus verhindern. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 installiert ist. Die Patch-ID lautet ACP2E-3838. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p9 - 2.4.4-p12, 2.4.5-p8 - 2.4.5-p11, 2.4.6-p6 - 2.4.6-p9, 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL Page Builder] CORS-Fehler verhindern das Speichern von Änderungen im Admin-Bedienfeld im Produktionsmodus.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich beim Admin Panel an.
1. Navigieren Sie zu **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Klicken Sie auf **[!UICONTROL Add New Page]**, oder wählen Sie eine bestehende CMS-Seite aus und klicken Sie auf **[!UICONTROL Edit]**.
1. Klicken Sie auf **[!UICONTROL Edit with Page Builder]**, um einen neuen Inhaltsbaustein hinzuzufügen oder einen vorhandenen Baustein zu bearbeiten.
1. Nehmen Sie beliebige Änderungen am Inhalt vor, z. B. das Hinzufügen von Text, Bildern oder anderen Elementen.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Save]**.

<u>Erwartete Ergebnisse</u>:

Der Seiteninhalt sollte erfolgreich und fehlerfrei gespeichert werden.

<u>Tatsächliche Ergebnisse</u>:

1. Die [!DNL Page Builder] Änderungen können nicht gespeichert werden.
1. Die Browser-Konsole protokolliert CORS-bezogene Fehler.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
