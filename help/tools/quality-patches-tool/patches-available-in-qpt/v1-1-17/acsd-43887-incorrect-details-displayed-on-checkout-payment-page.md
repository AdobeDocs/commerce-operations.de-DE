---
title: 'ACSD-43887: Falsche Details auf der Kasse Zahlungsseite angezeigt'
description: Mit dem Patch ACSD-43887 wird das Problem behoben, dass falsche Details auf der Kaufbestätigungsseite angezeigt werden, wenn Bestellungen für Unternehmen aktiviert sind. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.17 installiert ist. Die Patch-ID ist ACSD-43887. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.
feature: B2B, Checkout, Orders, Payments, User Account
role: Admin
exl-id: e150f093-9f1a-4ba5-bdcf-90e7f42a29c3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '589'
ht-degree: 0%
---
# ACSD-43887: Falsche Details auf der Kasse Zahlungsseite angezeigt

Mit dem Patch ACSD-43887 wird das Problem behoben, dass falsche Details auf der Kaufbestätigungsseite angezeigt werden, wenn Bestellungen für Unternehmen aktiviert sind. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.17 installiert ist. Die Patch-ID ist ACSD-43887. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Wenn Bestellungen für Unternehmen aktiviert sind, werden auf der Zahlungsseite der Kasse falsche Details angezeigt.

<u>Voraussetzungen</u>:

1. B2B-Module werden installiert.
1. Firma aktivieren ist auf _Ja_ eingestellt. Zu **Stores** > **Konfigurationen** > **Allgemein** > **B2B-Funktionen** > **Unternehmen aktivieren** > **Ja**.
1. „Bestellungen aktivieren“ ist auf _Ja_ festgelegt. Gehen Sie zu Konfiguration für **Bestellvalidierung** > **Bestellungen aktivieren** > **Ja**.
1. PayPal Express ist als Zahlungsmethode konfiguriert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen eines virtuellen Produkts.
1. Registrieren Sie ein Unternehmenskonto über das Frontend bei einem Unternehmensadministrator.
1. Genehmigen Sie das Unternehmenskonto über das Backend und legen Sie **Bestellungen aktivieren** bei der Genehmigung des Unternehmens als _Ja_ fest.
1. Gehen Sie zum Frontend und melden Sie sich mit dem in Schritt zwei erstellten Unternehmensadministratorkonto an.
1. Erstellen Sie einen „Standardbenutzer“ für das Unternehmen. Wechseln Sie zu **Unternehmensbenutzer** > **Neuen Benutzer hinzufügen**.
1. Erstellen Sie eine „Genehmigungsregel“ für das Unternehmen. Zu **Genehmigungsregeln** > **Neue Regel hinzufügen**.

   * Regeltyp: Bestellsumme
   * Bestellsumme: ist größer oder gleich $1
   * Erfordert Genehmigung von: Unternehmensadministrator

1. Melden Sie sich ab und melden Sie sich mit dem Konto „Standardbenutzer“ an.
1. Fügen Sie das in Schritt 1 erstellte virtuelle Produkt zum Warenkorb hinzu und fahren Sie mit dem Checkout fort.
1. Select PayPal Express als Zahlungsmethode und klicken Sie auf **Bestellung aufgeben**.
1. Melden Sie sich ab und melden Sie sich mit dem Unternehmensadministratorkonto an.
1. Gehen Sie zu **Meine Bestellungen** und klicken Sie bei **Firmenbestellungen** auf **Anzeigen** für die in Schritt 9 erstellte Bestellung.
1. Validieren Sie die Bestellung. Der Bestellstatus muss „Genehmigt: Zahlung ausstehend“ lauten.
1. Melden Sie sich ab und melden Sie sich mit dem Firmenkonto „Standardbenutzer“ an.
1. Gehen Sie zu **Meine Bestellungen** > **Anzeigen** > **Bestellung aufgeben**.
1. Überprüfen Sie die **Bestellzusammenfassung**.

<u>Erwartete Ergebnisse</u>:

Die Bestellzusammenfassung zeigt korrekte Werte ungleich null an.

<u>Tatsächliche Ergebnisse</u>:

Der Gesamtwert für die Bestellzusammenfassung ist null.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
