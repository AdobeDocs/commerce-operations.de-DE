---
title: 'ACSD-49502: Herunterladbarer Link wurde nach der Aktualisierung [!DNL staging] nicht korrekt aktualisiert'
description: Wenden Sie den ACSD-49502-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem der herunterladbare Link nach der Anwendung einer [!DNL staging]-Aktualisierung auf das herunterladbare Produkt nicht korrekt aktualisiert wird.
feature: Staging
role: Admin
exl-id: 9bdc9a7e-4291-4438-9ba0-65fcab1f95bb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 0%
---
# ACSD-49502: Herunterladbarer Link wurde nach der Aktualisierung [!DNL staging] nicht korrekt aktualisiert

Mit dem Patch „ACSD-49502“ wird das Problem behoben, dass der herunterladbare Link nach der Anwendung einer Aktualisierung von [!DNL staging] auf das herunterladbare Produkt nicht korrekt aktualisiert wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 installiert ist. Die Patch-ID ist ACSD-49502. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der herunterladbare Link wird nach der Anwendung einer [!DNL staging]-Aktualisierung auf das herunterladbare Produkt nicht ordnungsgemäß aktualisiert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein herunterladbares Produkt mit Link(s).
1. Kundenkonto erstellen und sich anmelden.
1. Fügen Sie das herunterladbare Produkt aus der Storefront zum Warenkorb hinzu.
1. Planen Sie in **[!UICONTROL Admin]** ein neues Update für das herunterladbare Produkt, und lassen Sie das geplante Update abschließen.
1. Schließe die Bestellung auf der Storefront ab.

<u>Erwartete Ergebnisse</u>:

Herunterladbare Links bleiben bei Verwendung geplanter Updates erhalten, während sich zuvor hinzugefügte Produkte im Warenkorb befinden.

<u>Tatsächliche Ergebnisse</u>:

Herunterladbare Links fehlen sowohl auf den Seiten *[!UICONTROL My Account]* ([!UICONTROL My Downloadable Products]) der Kundin bzw. des Kunden als auch auf den Bestellansichtsseiten in **[!UICONTROL Admin]**.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
