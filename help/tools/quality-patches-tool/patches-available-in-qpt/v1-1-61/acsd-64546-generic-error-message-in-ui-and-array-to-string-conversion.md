---
title: 'ACSD-64546: Allgemeine Fehlermeldung in Benutzeroberfläche und Ausnahme bei der Konvertierung von Arrays in Zeichenfolgen während der Erstellung der UPS-Kennzeichnung'
description: Wenden Sie den Patch ACSD-64546 an, um das Adobe Commerce-Problem zu beheben, bei dem eine generische Fehlermeldung in der Benutzeroberfläche angezeigt wird und bei der Erstellung der UPS-Kennzeichnung die Ausnahme für die Konvertierung des Arrays in die Zeichenfolge protokolliert wird. Der Patch stellt sicher, dass der richtige Fehler in der Benutzeroberfläche und in den Protokollen angezeigt wird.
feature: Shipping/Delivery
role: Admin, Developer
exl-id: 458371bc-4afe-4675-b090-5797e05c5b88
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
source-wordcount: '394'
ht-degree: 0%
---
# ACSD-64546: Generische Fehlermeldung in Benutzeroberfläche und *Konvertierung von Array in Zeichenfolge* Ausnahme bei der Erstellung der UPS-Kennzeichnung

Der Patch „ACSD-64546“ behebt das Problem, dass eine generische Fehlermeldung in der Benutzeroberfläche angezeigt wird und die Ausnahme *Array in String-Konvertierung* während der Erstellung der UPS-Kennzeichnung protokolliert wird, um sicherzustellen, dass in der Benutzeroberfläche und den Protokollen der richtige Fehler angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.61 installiert ist. Die Patch-ID ist ACSD-64546. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**
* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

In der Benutzeroberfläche wird eine allgemeine Fehlermeldung angezeigt und die *Konvertierung von Array in Zeichenfolge* tritt während der Erstellung der UPS-Kennzeichnung auf.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein Kundenkonto mit einer gültigen Adresse.
1. Gehen Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL GENERAL]** > **[!UICONTROL General]** > **[!UICONTROL Store Information]** und fügen Sie eine gültige Adresse hinzu.
1. Gehen Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL SALES]** > **[!UICONTROL Shipping settings]** > **[!UICONTROL Origin]** und fügen Sie eine gültige Adresse hinzu.
1. Wechseln Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL SALES]** > **[!UICONTROL Delivery methods]** > **[!UICONTROL UPS]** und konfigurieren Sie UPS.
1. Bestellung mit [!UICONTROL UPS] aufgeben.
1. Entfernen Sie die UPS-Benutzer-ID und das Kennwort aus `core_config_data` in der Datenbank.
1. Konfigurationscache leeren.
1. Öffnen Sie die erstellte Bestellung in der Datei **[!UICONTROL Admin]**.
1. Erstellen Sie eine neue Sendung.
   1. Select aktiviert das Kontrollkästchen **[!UICONTROL Create Shipping Label]**.
   1. Klicken Sie auf **[!UICONTROL Submit shipment]**.
   1. Fügen Sie das Produkt zu einem Paket hinzu. Geben Sie die Paketgröße (Länge, Breite und Höhe) an.
   1. Klicken Sie auf **[!UICONTROL Save]**.

<u>Erwartete Ergebnisse</u>:

Die tatsächliche Fehlermeldung wird in der Benutzeroberfläche und in den Protokollen angezeigt.

<u>Tatsächliche Ergebnisse</u>:

* Der folgende Fehler wird in der Benutzeroberfläche angezeigt:
  *Fehler beim Erstellen der Versandkennzeichnung.*
* Die *Ausnahme bei der Konvertierung von Arrays in Zeichenfolgen* verhindert, dass die tatsächliche Fehlermeldung angezeigt oder in den Protokollen gespeichert wird.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:
* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: Upgrades und Patches > Anwenden von Patches im Handbuch zu Commerce in Cloud-Infrastruktur .

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:
* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
