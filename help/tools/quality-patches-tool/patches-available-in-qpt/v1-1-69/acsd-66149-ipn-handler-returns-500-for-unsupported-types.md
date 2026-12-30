---
title: 'ACSD-66149: IPN-Handler gibt *500* für nicht unterstützte Typen zurück'
description: Wenden Sie den Patch ACSD-66149 an, um das Adobe Commerce-Problem zu beheben, bei dem der IPN-Handler nicht unterstützte oder unbekannte IPN-Typen ignoriert, wodurch das Problem nicht protokolliert wird, der Prozess unterbrochen wird und außerdem ein 500-Fehler zurückgegeben wird.
feature: Payments
role: Admin, Developer
type: Troubleshooting
exl-id: d4794e24-1b6b-4bb5-b54c-9a248fa5f3bd
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
source-wordcount: '324'
ht-degree: 0%
---
# ACSD-66149: IPN-Handler gibt *500* für nicht unterstützte Typen zurück

Der Patch ACSD-66149 behebt das Problem, dass der IPN-Handler (Instant Payment Notification) einen 500-Fehler für nicht unterstützte oder unbekannte IPN-Typen zurückgibt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID ist ACSD-66149. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das Problem besteht darin, dass der IPN-Handler einen *500*-Fehler für nicht unterstützte oder unbekannte IPN-Typen zurückgibt. Es tritt auf, wenn PayPal IPN sendet, wobei einige Felder fehlen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein benutzerdefiniertes Modul, das alle Arten unbekannter IPN-Typen von PayPal emuliert.
1. Erstellen Sie mindestens ein Produkt.
1. Konfigurieren Sie PayPal Express mit Ihren eigenen Anmeldedaten.
1. Bestellen Sie bei PayPal Express.
1. Führen Sie den PayPal-Emulator aus.

<u>Erwartete Ergebnisse</u>:

Der Anwendungs-IPN-Handler ignoriert falsche IPN-Typen und erzeugt keine *500* Fehler:

`Order 000000001: Status processing — HTTP 500`

<u>Tatsächliche Ergebnisse</u>:

Die Anwendung erzeugt viele *500* Fehler bei der Verarbeitung falscher IPNs und verarbeitet sporadisch einige Bestellungen nicht, wenn die erwarteten Felder fehlen.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch
