---
title: 'ACSD-56886: Konfigurierbares Produkt ist nicht mehr vorrätig, wenn untergeordnete Produkte deaktiviert sind'
description: Wenden Sie den ACSD-56886-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem das konfigurierbare Produkt nicht mehr vorrätig ist, wenn Produkte deaktiviert sind.
feature: Products
role: Admin, Developer
exl-id: 5e9c1fd4-b56a-42c0-83e7-75e868213124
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 0%
---
# ACSD-56886: Konfigurierbares Produkt ist nicht mehr vorrätig, wenn untergeordnete Produkte deaktiviert sind

Mit dem Patch ACSD-56886 wird das Problem behoben, dass das konfigurierbare Produkt nicht mehr vorrätig ist, wenn untergeordnete Produkte deaktiviert sind. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.45 installiert ist. Die Patch-ID ist ACSD-56886. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das konfigurierbare Produkt ist nicht mehr vorrätig, wenn untergeordnete Produkte deaktiviert sind.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Administrator an.
1. Alle Indexer im Modus **[!UICONTROL Update By Schedule]** festlegen.
1. Erstellen Sie das folgende konfigurierbare Produkt:

   * Name = *TEST KONFIGURIERBAR 1*
   * Attribut = *Farbe*
   * Werte = *rot* und *schwarz*
   * Preis des **roten** untergeordneten Produkts = *$100*;
   * Preis des „schwarzen“ untergeordneten Produkts = *$200*.

1. Erstellen Sie das folgende geplante Update für das konfigurierbare Produkt:

   * Startdatum = *3* Minuten von jetzt.
   * Enddatum = *5* Minuten nach Startdatum.
   * Produktname = *TEST KONFIGURIERBAR 1 bearbeitet*.
   * Deaktivieren Sie das untergeordnete Produkt **red** im Abschnitt **Konfigurierbar**.

1. Warten Sie auf das Startdatum.
1. Öffnen Sie die konfigurierbaren Produktdetails in der Storefront.

<u>Erwartete Ergebnisse</u>:

Das konfigurierbare Produkt wird als **Auf Lager** mit der Kennzeichnung **So niedrig wie 200** angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Das konfigurierbare Produkt wird als **Nicht vorrätig** angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
