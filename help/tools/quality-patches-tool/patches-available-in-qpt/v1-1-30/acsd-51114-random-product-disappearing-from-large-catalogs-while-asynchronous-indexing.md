---
title: 'ACSD-51114: Zufällige Produkte verschwanden aus großen Katalogen, wenn die asynchrone Indizierung aktiviert war'
description: Wenden Sie den Patch ACSD-51114 an, um das Adobe Commerce-Problem zu beheben. Zufällige Produkte verschwanden aus großen Katalogen, wenn die asynchrone Indizierung aktiviert wurde.
feature: Catalog Management, Categories, Products
role: Admin
exl-id: ab1816ef-fb09-46e7-8102-32865f806874
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 0%
---
# ACSD-51114: Zufällige Produkte verschwanden aus großen Katalogen, wenn die asynchrone Indizierung aktiviert war

>[!NOTE]
>
>Dieser Patch ist veraltet.

Mit dem Patch ACSD-51114 wird das Problem behoben, dass zufällige Produkte aus großen Katalogen verschwanden, wenn die asynchrone Indizierung aktiviert war. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 installiert ist. Die Patch-ID ist ACSD-51114. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Zufällige Produkte werden aus großen Katalogen ausgeblendet, wenn die asynchrone Indizierung aktiviert ist.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen Satz von 10 Produkten.
1. Setzen Sie alle Indexer auf den Modus **[!UICONTROL Update on Save]**.
1. Erstellen Sie eine Kategorie und weisen Sie ihr alle Produkte zu.
1. Deaktivieren Sie alle Produkte.
1. Öffnen Sie die Kategorie und stellen Sie sicher, dass keine Produkte vorhanden sind.
1. Setzen Sie alle Indexer auf den Modus **[!UICONTROL Update on Schedule]**.
1. `DEFAULT_BATCH_SIZE` auf 2 in `lib/internal/Magento/Framework/Mview/View.php#L31` festlegen.
1. Aktivieren Sie Produkte in der folgenden Reihenfolge: 1., 9., 2., 5., 10., 3.
1. Cron-Befehl ausführen.
1. Öffnen Sie die Kategorie erneut.

<u>Erwartete Ergebnisse</u>:

Alle aktivierten Produkte werden angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Es werden nicht alle aktivierten Produkte angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
