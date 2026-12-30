---
title: 'ACSD-61622: [!DNL FedEx] kontospezifische Raten fehlen in der REST-API-Antwort'
description: Wenden Sie den Patch ACSD-61622 an, um das Adobe Commerce-Problem zu beheben, bei dem [!DNL FedEx] kontospezifische Raten in der REST-API-Antwort fehlen.
feature: Shipping/Delivery
role: Admin, Developer
exl-id: 59e33dc4-3f9b-4590-95b6-e98c77e750ee
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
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
source-wordcount: '343'
ht-degree: 0%
---
# ACSD-61622: [!DNL FedEx] kontospezifische Raten fehlen in der REST-API-Antwort

Der Patch ACSD-61622 behebt das Problem, dass in der REST-API-Antwort [!DNL FedEx's] kontospezifische Raten fehlen. Der Anforderungstyp `ACCOUNT` für die Rate wird der REST-API-Anfrage hinzugefügt, die von Adobe Commerce an [!DNL FedEx] gesendet wird. Dadurch wird eine Antwort zurückgegeben, die der SOAP-API-Antwort ähnelt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 installiert ist. Die Patch-ID ist ACSD-61622. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL FedEx's] kontospezifische Raten fehlen in der REST-API-Antwort.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie eine neue Adobe Commerce-Instanz.
1. Erstellen Sie ein einfaches Produkt mit einem Gewicht von 5 lbs.
1. [!DNL FedEx] für REST-API konfigurieren.
1. Versandmethode [!DNL FedEx] aktivieren und Cache löschen.
1. Beobachten der Protokolldatei starten: `var/log/shipping.log`
1. Fügen Sie ein einfaches Produkt zum Warenkorb hinzu und gehen Sie an der Kasse zur Versandseite. Beispiel für Kundendaten:

   * Postleitzahl: 58601
   * Namen: John Doe
   * Anschrift: 196 Eulalia Burg
   * Land: USA
   * Bundesstaat: North Dakota
   * Telefonnummer: 187-563-3627

<u>Erwartete Ergebnisse</u>:

`PAYOR_ACCOUNT_PACKAGE` Raten sind in der REST-API-Antwort verfügbar, ähnlich wie bei SOAP-API-Antworten.

<u>Tatsächliche Ergebnisse</u>:

In der Antwort sind nur `PAYOR_LIST_PACKAGE` Tarife verfügbar, d. h. es gibt keine ausgehandelten (Konto-)Tarife von [!DNL FedEx].

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
