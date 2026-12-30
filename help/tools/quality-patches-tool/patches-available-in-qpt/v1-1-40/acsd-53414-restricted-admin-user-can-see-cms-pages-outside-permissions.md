---
title: 'ACSD-53414: Administratoren mit eingeschränkter Zugriffsberechtigung können CMS-Seiten außerhalb ihres Zugriffsbereichs anzeigen'
description: Wenden Sie den Patch „ACSD-53414“ an, um das Adobe Commerce-Problem zu beheben, bei dem ein Benutzer mit eingeschränktem Administratorzugriff CMS-Seiten außerhalb seines Berechtigungsbereichs sehen kann.
feature: CMS
role: Admin, Developer
exl-id: 86658336-679b-4fe0-9d26-56064ff0c604
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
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
source-wordcount: '353'
ht-degree: 0%
---
# ACSD-53414: Administratoren mit eingeschränkter Zugriffsberechtigung können CMS-Seiten außerhalb ihres Zugriffsbereichs anzeigen

Mit dem Patch „ACSD-53414“ wird das Problem behoben, dass ein Admin-Benutzer mit eingeschränkten Rechten CMS-Seiten außerhalb seines Berechtigungsbereichs sehen kann. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.40 installiert ist. Die Patch-ID ist ACSD-53414. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Administratoren mit eingeschränkten Rechten können CMS-Seiten über ihren Berechtigungsbereich hinaus anzeigen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine neue Website („sub_website„), einen Store („sub_store„) und einen Store („storeview„).
1. Erstellen Sie eine Rolle „sub_expert“, die den Umfang von sub_website und sub_store zulässt. Nur die folgenden Berechtigungen zuweisen: [!UICONTROL Dashboard] und [!UICONTROL Pages].
1. Erstellen Sie einen neuen Admin-Benutzer und weisen Sie ihn der Rolle sub_expert zu.
1. Weisen Sie die folgenden CSM-Seiten zu „sub_storeview“ und „Standard-storeview“ zu.

   * [!UICONTROL 404 Not Found] > Untergeordnete Storeview
   * [!UICONTROL 503 Service Unavailable] > Standardmäßige Storeview

1. Melden Sie sich bei Admin mit dem in Schritt 3 erstellten Admin-Benutzer an.
1. Überprüfen Sie das CMS-Seitenraster.

<u>Erwartete Ergebnisse</u>:

Die Seite *[!UICONTROL 503 Service Unavailable]* ist für den Web-Administrator nicht sichtbar.

<u>Tatsächliche Ergebnisse</u>:

*[!UICONTROL 503 Service Unavailable]* ist für den Web-Administrator sichtbar.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
