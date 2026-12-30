---
title: 'ACSD-51845: Nachfolgende Produkte mit Stufenpreisen und verschiedenen Attributsätzen können nicht über asynchrone Massenverarbeitung aktualisiert werden [!DNL API]'
description: Wenden Sie den Patch „ACSD-51845“ an, um das Adobe Commerce-Problem zu beheben, bei dem Sie nachfolgende Produkte nicht über asynchrone Massenvorgänge [!DNL REST API] mit Stufenpreisen und verschiedenen Attributsätzen aktualisieren können.
feature: REST, Products
role: Admin
exl-id: 83d97946-83da-4c1b-8f2a-21a64ee84e93
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 0%
---
# ACSD-51845: Nachfolgende Produkte mit Stufenpreisen und verschiedenen Attributsätzen können nicht über asynchrone Massenverarbeitung aktualisiert werden [!DNL API]

Mit dem Patch „ACSD-51845“ wird das Problem behoben, dass nachfolgende Produkte mit Stufenpreisen und verschiedenen Attributsätzen nicht über asynchrone Massenvorgänge [!DNL REST API] aktualisiert werden können. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-51845. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Aktualisierung schlägt für nachfolgende Produkte mit Stufenpreisen und verschiedenen Attributsätzen über die asynchrone Massenaktualisierung [!DNL REST API] fehl.

<u>Schritte zur Reproduktion</u>:

1. [!DNL RabbitMQ] konfigurieren.
1. Erstellen Sie zwei Attributsätze.
1. Erstellen Sie zwei **einfache Produkte** und weisen Sie jedes Produkt einem anderen Attributsatz zu.
1. Fügen Sie für jedes Produkt einen **Kundengruppenpreis** hinzu.
1. Beide Produkte werden in derselben Massenaktualisierung [!DNL API] aktualisiert.
1. Stellen Sie sicher, dass der Befehl `bin/magento queue:consumers:start async.operations.all` ausgeführt wird.
1. Status der Massenaktualisierung [!DNL API] überprüfen.

<u>Erwartete Ergebnisse</u>:

Die Ausführung des Services war erfolgreich.

<u>Tatsächliche Ergebnisse</u>:

Das System gibt die Fehlermeldung zurück: *Das Produkt konnte nicht gespeichert werden. Bitte erneut versuchen.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
