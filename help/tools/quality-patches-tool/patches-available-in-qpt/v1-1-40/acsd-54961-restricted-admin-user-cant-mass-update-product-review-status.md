---
title: 'ACSD-54961: Eingeschränkter Admin-Benutzer kann [!UICONTROL Product Review status] nicht global aktualisieren'
description: Wenden Sie den Patch ACSD-54961 an, um das Adobe Commerce-Problem zu beheben, bei dem ein eingeschränkter Admin-Benutzer den Produktüberprüfungsstatus nicht massenweise aktualisieren kann.
feature: Products
role: Admin, Developer
exl-id: d303365c-d7c7-4aca-9f33-75d67bcbe573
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
source-wordcount: '322'
ht-degree: 0%
---
# ACSD-54961: Eingeschränkter Admin-Benutzer kann [!UICONTROL Product Review status] nicht global aktualisieren

Mit dem Patch „ACSD-54961“ wird das Problem behoben, dass ein Benutzer mit eingeschränkten Administratorrechten keine Massenaktualisierung [!UICONTROL Product Review status] durchführen kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.40 installiert ist. Die Patch-ID ist ACSD-54961. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.0 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Ein Benutzer mit eingeschränkter Administratorberechtigung kann keine Massenaktualisierung von [!UICONTROL Product Review status] durchführen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine zusätzliche Website-, Store- und Store-Ansicht.
1. Fügen Sie ein Produkt zum 2. Store hinzu und fügen Sie dann eine Überprüfung hinzu.
1. Erstellen Sie einen eingeschränkten Admin-Benutzer mit Zugriff nur auf den zweiten Store.
1. Melden Sie sich als eingeschränkter Admin-Benutzer an, gehen Sie dann zu **[!UICONTROL &#x200B; Marketings]** > **[!UICONTROL Reviews]** > **[!UICONTROL Mass Update]** und setzen Sie den **Status** auf *Genehmigt* oder *Ausstehend*.

<u>Erwartete Ergebnisse</u>:

Der Benutzer mit eingeschränktem Administratorzugriff kann Überprüfungen mithilfe der Aktion **[!UICONTROL Mass Update]** aktualisieren.

<u>Tatsächliche Ergebnisse</u>:

Fehler beim Aktualisieren der Überprüfungen mit der Aktion **[!UICONTROL Mass Update]**.<br>
`var/log/exception.log` enthält einen ähnlichen Fehler:

```text
report.CRITICAL: TypeError: array_intersect(): Argument #1 ($array) must be of type array, null given in app/code/Magento/AdminGws/Model/Models.php:439
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
