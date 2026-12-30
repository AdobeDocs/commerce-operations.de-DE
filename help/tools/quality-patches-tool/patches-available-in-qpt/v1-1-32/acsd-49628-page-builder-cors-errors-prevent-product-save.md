---
title: 'ACSD-49628: [!DNL Page Builder] CORS-Fehler verhindern das Speichern des Produkts'
description: Wenden Sie den Patch „ACSD-49628“ an, um das Adobe Commerce-Problem zu beheben, bei dem die [!DNL Page Builder] CORS-Fehler das Speichern des Produkts verhindern.
feature: Categories, Page Builder, Products
role: Admin
exl-id: 5bceddfa-5fbf-4ebe-a233-de7720764849
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '338'
ht-degree: 3%
---
# ACSD-49628: [!DNL Page Builder] CORS-Fehler verhindern das Speichern des Produkts

Der Patch „ACSD-49628“ behebt das Problem, dass [!DNL Page Builder] CORS-Fehler einen Administrator daran hindern, ein Produkt zu speichern. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.32 installiert ist. Die Patch-ID ist ACSD-49628. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!DNL Page Builder] CORS-Fehler verhindern das Speichern eines Produkts.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich als Administrator an.
1. Erstellen Sie eine Benutzerrolle mit den folgenden Berechtigungen:

   * **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Products]**.
   * **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Categories]**.

1. Keine *[!UICONTROL Content]* Berechtigungen hinzufügen.
1. Erstellen Sie einen weiteren Admin-Benutzer und weisen Sie diesem Benutzer die oben erstellten Rollen zu.
1. Erstellen Sie ein Produkt und melden Sie sich ab.
1. Melden Sie sich als zweiter Administrator an.
1. Versuchen Sie, das Produkt zu bearbeiten und zu speichern.

<u>Erwartete Ergebnisse</u>:

Der zweite Administrator kann das Produkt speichern, aber die Schaltfläche **[!UICONTROL Edit with Page Builder]** wird dem Administrator ohne *[!UICONTROL Content]*-Berechtigungen nicht angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Der zweite Administrator kann das Produkt aufgrund mehrerer [!DNL Page Builder] Fehler nicht speichern.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
