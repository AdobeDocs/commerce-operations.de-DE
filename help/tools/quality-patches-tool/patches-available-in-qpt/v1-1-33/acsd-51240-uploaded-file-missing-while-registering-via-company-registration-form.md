---
title: 'ACSD-51240: Hochgeladene Datei fehlt bei der Registrierung über das Unternehmensregistrierungsformular'
description: Wenden Sie den Patch ACSD-51240 an, um das Adobe Commerce-Problem zu beheben, bei dem die hochgeladene Datei bei der Registrierung über das Unternehmensregistrierungsformular fehlt.
exl-id: 78e339d6-435e-4856-9f57-98bb955d093c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '326'
ht-degree: 0%
---
# ACSD-51240: Hochgeladene Datei fehlt bei der Registrierung über das Unternehmensregistrierungsformular

>[!NOTE]
>
>Dieser Patch wurde durch [ACSD-55628](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-42/acsd-55628-upload-file-company-registration-form-replace-file-customer-attribute-storefront.md) ersetzt.

Mit dem Patch ACSD-51240 wird das Problem behoben, dass die hochgeladene Datei bei der Registrierung über das Unternehmensregistrierungsformular fehlt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 installiert ist. Die Patch-ID ist ACSD-51240. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 &lt; 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Hochgeladene Datei fehlt bei der Registrierung über das Unternehmensregistrierungsformular.

<u>Schritte zur Reproduktion</u>:

1. Satz **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL B2B >Company]** > **[!UICONTROL Enable]** = *Ja*.
1. Erstellen Sie ein neues Kundenattribut vom Typ **[!UICONTROL File]**, legen Sie **[!UICONTROL Show in StoreFront]** = *Ja* fest und wählen Sie **[!UICONTROL all forms]** aus.
1. Erstellen Sie ein neues Unternehmen in der Storefront und laden Sie ein Bild für das neue Attribut hoch.
Öffnen Sie das Unternehmen und den Admin-Benutzer in der Storefront.

<u>Erwartete Ergebnisse</u>:

Die hochgeladene Datei wird angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Die hochgeladene Datei wird weder auf der Firmenseite noch auf der Admin-Kundenseite in der [!UICONTROL Commerce Admin] angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
