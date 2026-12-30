---
title: 'ACSD-50815: Dezimalzahl für einfaches Produkt kann nicht für neue gebündelte Produktoption verwendet werden'
description: Wenden Sie den Patch ACSD-50815 an, um das Adobe Commerce-Problem zu beheben, bei dem die Dezimalzahl für ein einfaches Produkt nicht für eine neue gebündelte Produktoption verwendet werden kann.
feature: Products
role: Admin
exl-id: 5cd69abe-bd88-497d-9696-804c787b73ef
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '356'
ht-degree: 0%
---
# ACSD-50815: Dezimalzahl für einfaches Produkt kann nicht für neue gebündelte Produktoption verwendet werden

Mit dem Patch ACSD-50815 wird das Problem behoben, dass die Dezimalmenge für ein einfaches Produkt nicht für eine neue gebündelte Produktoption verwendet werden kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.35 installiert ist. Die Patch-ID ist ACSD-50815. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.5-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Dezimalzahl für ein einfaches Produkt kann nicht für eine neue gebündelte Produktoption verwendet werden.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Administrator an.
1. Erstellen Sie ein neues einfaches Produkt.
   * Im Fenster **[!UICONTROL Advanced Inventory]** [!UICONTROL Qty Uses Decimal] = [!UICONTROL Yes] festlegen.
   * Speichern Sie das einfache Produkt.
1. Erstellen Sie ein neues gebündeltes Produkt.
1. Beliebige Option hinzufügen.
1. Fügen Sie dieser Option das einfache Produkt hinzu.
1. Legen Sie eine Dezimalzahl für das einfache Produkt in der Option für gebündelte Produkte fest. Beispiel: 1.5.

<u>Erwartete Ergebnisse</u>:

Es ist möglich, eine Dezimalzahl festzulegen. Keine Fehler angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Der Fehler *Bitte geben Sie eine gültige Zahl in dieses Feld ein* wird angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
