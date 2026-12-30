---
title: 'ACSD-50512: Fehler beim Aktualisieren des Startdatums für ein herunterladbares Produkt-Staging-Update'
description: Wenden Sie den Patch ACSD-51892 an, um das Leistungsproblem von Adobe Commerce zu beheben, bei dem der Fehler * Der herunterladbare Link steht in keiner Verbindung mit dem Produkt.Überprüfen Sie den Link und versuchen Sie es erneut*, tritt beim Aktualisieren des Startdatums für ein herunterladbares Produkt-Staging-Update auf.
feature: Products, Staging
role: Admin
exl-id: 9c3b4d45-c500-46a7-8679-a8aa9e0a66d6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '382'
ht-degree: 0%
---
# ACSD-50512: Fehler beim Aktualisieren des Startdatums für das herunterladbare Produkt-Staging-Update

Der Patch „ACSD-50512“ behebt das Problem, dass der Fehler *Der herunterladbare Link nicht mit dem Produkt zusammenhängt. Überprüfen Sie den Link und versuchen Sie es erneut*. Dieser Fehler tritt auf, wenn das Startdatum für ein herunterladbares Produkt-Staging-Update aktualisiert wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.33 installiert ist. Die Patch-ID ist ACSD-51502. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Fehler *Der herunterladbare Link ist nicht mit dem Produkt verbunden. Überprüfen Sie den Link und versuchen Sie es erneut*. Dieser Fehler tritt auf, wenn das Startdatum für ein herunterladbares Produkt-Staging-Update aktualisiert wird.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein herunterladbares Produkt mit *herunterladbaren Links* und *Beispiel-Links*.
1. Erstellen Sie eine geplante Aktualisierung für dasselbe Produkt und speichern Sie das Produkt.
1. Bearbeiten Sie das vorkonfigurierte geplante Update (ab Schritt 2) und ändern Sie das Startdatum.
1. Speichern Sie die geplante Aktualisierung.

<u>Erwartete Ergebnisse</u>:

Die Änderungen am geplanten Update wurden erfolgreich gespeichert.

<u>Tatsächliche Ergebnisse</u>:

Sie erhalten die Fehlermeldung: *Der herunterladbare Link ist nicht mit dem Produkt verknüpft. Link überprüfen und erneut versuchen*.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
