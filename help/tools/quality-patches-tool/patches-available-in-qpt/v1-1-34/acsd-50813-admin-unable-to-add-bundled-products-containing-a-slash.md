---
title: 'ACSD-50813: Der Administrator kann keine gebündelten Produkte mit einem Schrägstrich hinzufügen'
description: Wenden Sie den Patch ACSD-50813 an, um das Leistungsproblem von Adobe Commerce zu beheben, bei dem der Administrator bzw. die Administratorin nicht gebündelte Produkte mit einem Schrägstrich (“/„) in der SKU mit der Funktion „Produkte nach SKU hinzufügen“ zur Administratorbestellung hinzufügen kann.
exl-id: ff6fa673-bac1-4ef8-a427-60c2f56068f3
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
source-wordcount: '368'
ht-degree: 0%
---
# ACSD-50813: Der Administrator kann keine gebündelten Produkte mit einem Schrägstrich hinzufügen

Der Patch „ACSD-50813“ behebt das Problem, dass der Administrator gebündelte Produkte mit einem Schrägstrich (`/`) in der SKU mit der Funktion *[!UICONTROL Add Products by SKU]* nicht zur Administratorreihenfolge hinzufügen kann. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.34 installiert ist. Die Patch-ID ist ACSD-50813. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Administrator kann keine gebündelten Produkte mit einem Schrägstrich (`/`) in der SKU mit der Funktion *[!UICONTROL Add Products by SKU]* zur Administratorreihenfolge hinzufügen.

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Erstellen Sie ein einfaches Produkt.
1. Erstellen Sie ein neues gebündeltes Produkt.
1. Fügen Sie in der Mitte der SKU einen Schrägstrich (`/`) hinzu (Beispiel: *Bu/ndle*).
1. Fügen Sie eine gebündelte Option mit **[!UICONTROL Input Type]** = *[!UICONTROL Dropdown]* hinzu.
1. Weisen Sie der Option mindestens ein einfaches Produkt zu.
1. Wechseln Sie zu **[!UICONTROL Sales]** > **[!UICONTROL Orders]** und erstellen Sie eine neue Bestellung.
1. Klicken Sie auf **[!UICONTROL Add Products by SKU]**.
1. Geben Sie Ihre SKU ein und klicken Sie auf **[!UICONTROL Add to Order]**.
1. Öffnen Sie die Browser-Konsole.
1. Klicken Sie auf **[!UICONTROL Configure]**.

<u>Erwartete Ergebnisse</u>:

Es liegt kein Fehler vor.

<u>Tatsächliche Ergebnisse</u>:

JS-Fehler in der Konsole:

*Nicht erfasster Fehler: Syntaxfehler, nicht erkannter Ausdruck: div[id=sku_bu/ndle]*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
