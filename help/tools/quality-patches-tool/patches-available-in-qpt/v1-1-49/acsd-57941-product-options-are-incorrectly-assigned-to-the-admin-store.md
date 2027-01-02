---
title: 'ACSD-57941: Produktoptionen werden fälschlicherweise dem Admin Store zugewiesen'
description: Wenden Sie den Patch ACSD-57941 an, um das Adobe Commerce-Problem zu beheben, bei dem Produktoptionen fälschlicherweise dem Admin-Store anstelle den jeweiligen Stores zugewiesen werden.
feature: Products
role: Admin, Developer
exl-id: a78c1797-c366-4931-b036-966d3dcf59bb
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
source-wordcount: '314'
ht-degree: 0%
---
# ACSD-57941: Produktoptionen werden fälschlicherweise dem Admin Store zugewiesen

Mit dem Patch ACSD-57941 wird das Problem behoben, dass die Produktoptionen fälschlicherweise dem Admin Store anstelle den jeweiligen Stores zugewiesen werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.49 installiert ist. Die Patch-ID ist ACSD-57941. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Produktoptionen werden fälschlicherweise dem Admin Store anstelle der jeweiligen Stores zugewiesen.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt.
1. Importieren Sie dasselbe Produkt mit einigen benutzerdefinierten Optionen.
1. Wechseln Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]** und öffnen Sie das erstellte Produkt. Klicken Sie auf **[!UICONTROL Customizable options]** und stellen Sie sicher, dass die importierten Optionen sichtbar sind.
1. Importieren Sie dieselbe Datei noch einige Male.

<u>Erwartete Ergebnisse</u>:

Benutzerdefinierte Optionen werden aktualisiert.

<u>Tatsächliche Ergebnisse</u>:

Benutzerdefinierte Produktoptionen werden dupliziert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
