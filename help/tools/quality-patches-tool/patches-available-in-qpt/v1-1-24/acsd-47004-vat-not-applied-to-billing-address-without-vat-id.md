---
title: 'ACSD-47004: MwSt. nicht auf Rechnungsadresse ohne MwSt.-Kennung erhoben'
description: Wenden Sie den Patch ACSD-47004 an, um das Adobe Commerce-Problem zu beheben, bei dem auf eine Rechnungsadresse ohne MwSt.-Kennung keine MwSt. angewendet wird.
feature: Customer Service, Shipping/Delivery, Orders
role: Admin
exl-id: 72a64937-1c04-4fc2-bc61-fd2056e24419
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
subfeature_v2:
  - id: deedbb4d-f1b7-58ea-a34a-de1f481f9d4c
    internal-label: Customer Service
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '355'
ht-degree: 1%
---
# ACSD-47004: MwSt. nicht auf Rechnungsadresse ohne MwSt.-Kennung erhoben

Mit dem Patch ACSD-47004 wird das Problem behoben, dass keine MwSt. auf eine Rechnungsadresse ohne MwSt.-Kennung angewendet wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 installiert ist. Die Patch-ID ist ACSD-47004. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Auf eine Rechnungsadresse ohne MwSt.-Kennung wird keine MwSt. erhoben.

<u>Schritte zur Reproduktion</u>:

1. Öffnen Sie [!UICONTROL Commerce Admin] > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Customer Configuration]** > **[!UICONTROL Create New Account Options]** und legen Sie **[!UICONTROL Enable Automatic Assignment to Customer Group]** auf *[!UICONTROL Yes]* fest.
1. Legen Sie verschiedene Gruppen für MwSt.-ID-Validierungen fest. Beispiel:

   Einstellungsschnittstelle für die Überprüfung der MwSt.-ID in ![mit Konfigurationsoptionen für die Steuervalidierung](/help/assets/tools/vat-id-validations.png)

1. Registrieren Sie einen neuen Kunden.
1. Eine neue Standardadresse ohne MwSt. hinzufügen. Beispiel:

   ```text
   123 N University Dr
   Edmond, 73034
   Germany
   T: 0900000000
   ```

1. Vergewissern Sie sich, dass die Kundengruppe [!UICONTROL General] bleibt.
1. Bearbeiten Sie diese Adresse und fügen Sie eine gültige MwSt.-Nummer hinzu:

   ```text
   123 N University Dr
   Edmond, 73034
   Germany
   T: 0900000000
   VAT: DE329376919
   ```

1. Vergewissern Sie sich, dass die Gruppe des Kunden zu [!UICONTROL Retailer] geändert wurde.
1. Bearbeiten Sie die Adresse und entfernen Sie die MwSt.-Nummer:

   ```text
   123 N University Dr
   Edmond, 73034
   Germany
   T: 0900000000
   ```

<u>Erwartete Ergebnisse</u>:

Die Kundengruppe wird automatisch in die Standardgruppe [!UICONTROL General] geändert.

<u>Tatsächliche Ergebnisse</u>:

Die Kundengruppe wird nicht automatisch in die Standardgruppe [!UICONTROL General] geändert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
