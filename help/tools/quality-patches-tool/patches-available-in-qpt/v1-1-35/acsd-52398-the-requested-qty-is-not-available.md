---
title: 'ACSD-52398: Die angeforderte Menge ist nicht verfügbar, wenn versucht wird, die Menge des gebündelten Produkts zu aktualisieren'
description: Wenden Sie den ACSD-52398 Patch an, um das Adobe Commerce-Problem zu beheben, bei dem die angeforderte Menge nicht verfügbar ist, wenn Sie versuchen, die Menge eines gebündelten Produkts im Warenkorb in der Storefront zu aktualisieren.
feature: Shopping Cart, Quotes, Products
role: Admin
exl-id: 75fa5f96-22e7-40a2-8b8a-f44452e5124d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '372'
ht-degree: 0%
---
# ACSD-52398: Die angeforderte Menge ist nicht verfügbar, wenn versucht wird, die Menge des gebündelten Produkts zu aktualisieren

Mit dem Patch ACSD-52398 wird das Problem behoben, dass die angeforderte Menge nicht verfügbar ist, wenn versucht wird, die Menge eines gebündelten Produkts im Warenkorb in der Storefront zu aktualisieren. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-52398. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die angeforderte Menge ist nicht verfügbar, wenn versucht wird, die Menge eines gebündelten Produkts im Warenkorb in der Storefront zu aktualisieren.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie zwei einfache Produkte mit der Menge *1* und *10*.
1. Erstellen Sie ein gebündeltes Produkt mit den einfachen Produkten.
1. Fügen Sie das gebündelte Produkt zum Warenkorb hinzu.
1. Bearbeiten Sie das Produkt und versuchen Sie, die Menge für die Option, bei der *10* Elemente verfügbar sind, auf *3* zu aktualisieren.

<u>Erwartete Ergebnisse</u>:

Es liegt kein Fehler vor. Die Menge wurde erfolgreich aktualisiert, da für diese Option *10* Artikel auf Lager sind.

<u>Tatsächliche Ergebnisse</u>:

Folgender Fehler wird ausgegeben: *Die angeforderte Menge ist nicht verfügbar*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
