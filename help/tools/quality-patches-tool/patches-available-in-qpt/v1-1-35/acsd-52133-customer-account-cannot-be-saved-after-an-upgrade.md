---
title: 'ACSD-52133: Kundenkonto kann nach einem Upgrade nicht gespeichert werden'
description: Wenden Sie den Patch ACSD-52133 an, um das Adobe Commerce-Problem zu beheben, bei dem ein Kundenkonto nach einem Upgrade nicht gespeichert werden kann.
feature: Customers, Upgrade
role: Admin
exl-id: 4a0e6ed8-3e35-40ce-bb49-8ccfcde437a0
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: a8ae7a5a-6cdc-5922-bd0d-6feb44b04984
    internal-label: Upgrade
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '367'
ht-degree: 0%
---
# ACSD-52133: Kundenkonto kann nach einem Upgrade nicht gespeichert werden

>[!NOTE]
>
>Dieser Patch wird aufgrund eines Konflikts mit dem Sicherheits-Patch [APSB25-08](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-27149) nicht mehr unterstützt.

Mit dem Patch ACSD-52133 wird das Problem behoben, dass ein Kundenkonto nach einem Upgrade nicht gespeichert werden kann. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.35 installiert ist. Die Patch-ID ist ACSD-52133. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Kundenkonto kann nach einem Upgrade nicht gespeichert werden.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie Adobe Commerce Version 2.4.4.
1. Erstellen Sie einen Kunden.
1. Aktualisieren Sie Adobe Commerce auf 2.4.6 von der früheren Version 2.4.4, in der bereits ein Kunde erstellt wurde.
1. Legen Sie den Verschlüsselungsschlüssel in `env.php` wie folgt fest:

   `d337b914e91ff703b1e94ba4156aadf0`

1. Legen Sie die folgenden Werte für jeden Kunden unter der Tabelle `customer_entity` in der Datenbank fest:

   ```text
   -> rp_token as incr4869
   -> rp_token_created_at as "2021-04-29 20:06:14"
   ```

1. Navigieren Sie zu **[!UICONTROL Admin]** > **[!UICONTROL Customers]** > **[!UICONTROL All Customers]**.
1. Bearbeiten Sie den Kunden, für den die oben genannten Werte aktualisiert wurden.
1. Auf **[!UICONTROL Save Customer]** oder **[!UICONTROL Save and Continue Edit]** klicken

<u>Erwartete Ergebnisse</u>:

Der Kunde wurde erfolgreich und fehlerfrei gespeichert.

<u>Tatsächliche Ergebnisse</u>:

* Der Kundendatensatz wird nicht gespeichert.
* Der Administrator sieht die folgende Fehlermeldung: *Beim Speichern des Kunden ist ein Fehler aufgetreten.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur

## Verwandtes Lesen

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im Handbuch [!UICONTROL Quality Patches Tool], ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.
* [Best Practices für das Ändern von Datenbanktabellen](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) im Playbook für die Commerce-Implementierung

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
