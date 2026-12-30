---
title: 'ACSD-62629: Die Produktliste in Widgets zeigt falsche Kategorien an'
description: Wenden Sie den Patch ACSD-62629 an, um das Adobe Commerce-Problem zu beheben, bei dem eine in Widgets verwendete Produktliste die Kategoriebedingung nicht erfüllt.
feature: Page Content
role: Admin, Developer
exl-id: a7d6bd43-4b8b-48c4-ae9a-4093ac3a4110
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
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
source-wordcount: '332'
ht-degree: 0%
---
# ACSD-62629: Die Produktliste in Widgets zeigt falsche Kategorien an

Der Patch ACSD-62629 behebt das Problem, dass die in Widgets verwendete Produktliste die Kategoriebedingung nicht respektiert. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 installiert ist. Die Patch-ID ist ACSD-62629. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die in Widgets verwendete Produktliste berücksichtigt die Kategoriebedingung nicht.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen [!UICONTROL simple product] mit dem Namen TEST und fügen Sie ihn der Kategorie 1 hinzu.
1. Erstellen Sie eine Staging-Aktualisierung ohne Enddatum für das Testprodukt. Warten Sie, bis die Aktualisierung aktiv wird.
1. Erstellen Sie einen [!UICONTROL configurable product] mit dem Namen TEST 2 mit zwei untergeordneten Produkten und fügen Sie ihn Kategorie 2 hinzu.
1. Erstellen Sie eine weitere [!UICONTROL simple product] mit dem Namen TEST 5 und fügen Sie sie der Kategorie 1 hinzu.
1. Führen Sie eine vollständige Neuindizierung aus.
1. Navigieren Sie zu **[!UICONTROL Content]** > **[!UICONTROL Elements]** > **[!UICONTROL Pages]** und bearbeiten Sie die Startseite.
1. Fügen Sie ein [!UICONTROL Products]-Widget hinzu, bei dem *[!UICONTROL Appearance]* auf *[!UICONTROL Product Carousel]* und *[!UICONTROL Category]* auf Kategorie 2 eingestellt ist. Speichern Sie die Seite.
1. Wechseln Sie zum Frontend und öffnen Sie die Startseite.

<u>Erwartete Ergebnisse</u>:

Nur das (konfigurierbare) Produkt „TEST 2“ sollte auf der Seite vorhanden sein.

<u>Tatsächliche Ergebnisse</u>:

Auf der Seite sind sowohl das Produkt TEST 5 (einfach) als auch das Produkt TEST 2 (konfigurierbar) vorhanden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
