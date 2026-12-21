---
title: 'ACSD-52202: Die standardmäßige verkaufsfähige Lagermenge ändert sich irrtümlich auf 0, wenn die nicht standardmäßige Lagermenge in der richtigen Reihenfolge auf 0 gesetzt wird'
description: Wenden Sie den Patch ACSD-52202 an, um das Adobe Commerce-Problem zu beheben, bei dem sich eine standardmäßige Lagerverkaufsmenge irrtümlicherweise in 0 ändert, wenn der nicht standardmäßige Lagerbestand in einer Bestellung auf 0 Menge festgelegt ist.
feature: Inventory, Products
role: Admin
exl-id: 2ba5cc3b-9774-49f6-948f-371ab3c0c9df
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 0%
---
# ACSD-52202: Die Standardlagermenge ändert sich irrtümlich auf 0, wenn eine nicht standardmäßige Lagermenge in einem Auftrag auf 0 gesetzt wird

Mit dem Patch ACSD-52202 wird das Problem behoben, dass eine standardmäßige Lagerverkaufsmenge (Menge) irrtümlich auf 0 geändert wird, wenn die nicht standardmäßige Lagermenge in einer Bestellung auf 0 Menge eingestellt ist. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-52202. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Standardlagerverkaufsmenge ändert sich irrtümlich auf 0, wenn eine nicht standardmäßige Lagermenge in einem Auftrag auf 0 Menge eingestellt ist.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich bei [!DNL Admin] an.
1. **Website2** erstellen.
1. Benutzerdefinierte **Quelle2** erstellen.
1. Benutzerdefiniertes **Lager2** erstellen.
1. Weisen Sie **Quelle2** und **Lager2** der **Website1** und die Standardquelle und den Standardbestand der Standard-Website zu.
1. Erstellen Sie ein einfaches Produkt und weisen Sie **Menge** = *10* für die Standardquelle und **Menge** = *1* für die **Quelle2** zu.
1. Bestellung mit **Menge** = *1* für **Website2**.
1. Erstellen Sie eine Rechnung und eine Lieferung.
1. Überprüfen Sie die **verkaufsfähige Menge** des einfachen Produkts.

<u>Erwartete Ergebnisse</u>:

Die **verkaufbare Menge** = *10* für **Quelle2**.

<u>Tatsächliche Ergebnisse</u>:

Die **verkaufbare Menge** = *0* für beide Quellen.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
