---
title: 'ACSD-51149: Geplantes [!UICONTROL ImportExport] mit aktiviertem [!UICONTROL Catalog Permissions] macht Indexer ungültig'
description: Wenden Sie den Patch „ACSD-51149“ an, um das Leistungsproblem von Adobe Commerce zu beheben, bei dem das geplante [!UICONTROL ImportExport] mit aktiviertem [!UICONTROL Catalog Permissions] Indexer ungültig macht.
feature: Cache, Data Import/Export
role: Admin
exl-id: eafc69ab-ec81-4192-85f8-a235f0a131a9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '305'
ht-degree: 0%
---
# ACSD-51149: Geplantes [!UICONTROL ImportExport] mit aktiviertem [!UICONTROL Catalog Permissions] macht Indexer ungültig

Der Patch „ACSD-51149“ behebt das Problem, dass der geplante [!UICONTROL ImportExport] mit aktiviertem [!UICONTROL Catalog Permissions] Indexer ungültig macht. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-51149. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Geplante [!UICONTROL ImportExport] mit aktiviertem [!UICONTROL Catalog Permissions] machen Indexer ungültig.

<u>Schritte zur Reproduktion</u>:

1. *[!UICONTROL Catalog Permissions]* aktivieren.
1. Alle Indexer auf *[!UICONTROL Update by Schedule]* setzen.
1. Erstellen Sie ein einfaches Produkt.
1. Dieses Produkt über **[!UICONTROL System]** > **[!UICONTROL Data Transfer]** > **[!UICONTROL Export]** exportieren.
1. Laden Sie die exportierte CSV-Datei herunter und legen Sie sie in `<AC root folder>/var/import` ab.
1. Erstellen Sie einen geplanten Produktimport mit der heruntergeladenen CSV-Datei.
1. Vollständige Neuindizierung ausführen.
1. Überprüfen Sie den Status der Indexer. Alle Indexer sollten den Status *[!UICONTROL Ready]* haben.
1. Führen Sie den erstellten geplanten Import aus dem Raster aus.
1. Überprüfen Sie den Status der Indizes.

<u>Erwartete Ergebnisse</u>:

Alle Indexer haben den Status *[!UICONTROL Ready]*.

<u>Tatsächliche Ergebnisse</u>:

Einige der Indexer befinden sich im Status *[!UICONTROL Reindex Required]*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
