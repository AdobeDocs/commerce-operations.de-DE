---
title: 'ACSD-56616: Schaufenster-Anzeige von gebündelten Produkten während einfacher Lagerknappheit'
description: Wenden Sie den Patch ACSD-56616 an, um das Adobe Commerce-Problem zu beheben, bei dem gebündelte Produkte unerwartet in der Storefront angezeigt werden, wenn alle zugehörigen einfachen Produkte nicht vorrätig sind.
feature: Products
role: Admin, Developer
exl-id: 8b225d9d-1898-4c4d-81be-7b92cbf7d06f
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
source-wordcount: '393'
ht-degree: 0%
---
# ACSD-56616: Schaufenster-Anzeige von gebündelten Produkten während einfacher Lagerknappheit.

Mit dem Patch ACSD-56616 wird das Problem behoben, dass gebündelte Produkte unerwartet in der Storefront angezeigt werden, wenn alle zugehörigen einfachen Produkte nicht vorrätig sind. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.45 installiert ist. Die Patch-ID ist ACSD-56616. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.5-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Falsche Schaufensteranzeige von gebündelten Produkten während einfacher Lagerknappheit.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine neue Website/Storefront/Store-Front.
1. Erstellen Sie eine neue Quelle.
1. Erstellen Sie ein neues Lager und weisen Sie es der neu erstellten Website zu.
1. Indexer so konfigurieren, dass die Aktualisierung planmäßig erfolgt.
1. Generieren Sie zwei einfache Produkte, S1 (Menge = 1) und S2 (Menge = 1), und weisen Sie sie dem neuen Lager und der neuen Website zu.
1. Erstellen Sie ein *gebündeltes1*-Produkt, verknüpfen Sie es mit einer neuen Website und platzieren Sie es in der Kategorie *CAT*.
1. Definieren Sie zwei erforderliche Dropdown-Optionen und verknüpfen Sie das einfache Produkt *S1* mit Option1 und *S2* mit Option2.
1. Speichern Sie die Produkte.
1. Navigieren Sie zu **[!UICONTROL System]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Web]** und aktivieren Sie *Store-Code zur URL hinzufügen* = *Ja*.
1. Öffnen Sie die Storefront und kaufen Sie das gebündelte Produkt.
1. Führen Sie Cron zweimal aus.
1. Kehren Sie zur Kategorie *CAT* zurück.

<u>Erwartete Ergebnisse</u>:

Das Produkt *Bundle1* ist nicht vorrätig.

<u>Tatsächliche Ergebnisse</u>:

Das *Bundle1* Produkt ist sichtbar mit Preis = *$0*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
