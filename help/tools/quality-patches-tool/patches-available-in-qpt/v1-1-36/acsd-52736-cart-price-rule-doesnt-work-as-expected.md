---
title: 'ACSD-52736: [!UICONTROL Cart Price Rule] funktioniert nicht erwartungsgemäß'
description: Wenden Sie den ACSD-52736-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem ein [!UICONTROL Cart Price Rule], der die Anforderungen für konfigurierbare Produktmenge enthält, nicht wie erwartet funktioniert.
feature: Shopping Cart, Products
role: Admin, Developer
exl-id: 80c3b14e-62ce-4cfc-b1ff-968e70e3a6f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52736: [!UICONTROL Cart Price Rule] funktioniert nicht erwartungsgemäß

Der Patch ACSD-52736 behebt das Problem, dass ein [!UICONTROL Cart Price Rule], der die Anforderungen für konfigurierbare Produktmenge enthält, nicht wie erwartet funktioniert. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.36 installiert ist. Die Patch-ID ist ACSD-52736. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.5-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Eine [!UICONTROL Cart Price Rule], die die Anforderungen für eine konfigurierbare Produktmenge enthält, funktioniert nicht wie erwartet.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Warenkorbregel:
   * [!UICONTROL Apply] = Prozentsatz des Produktpreisrabatts
   * [!UICONTROL Discount Amount] = 60
   * [!UICONTROL Maximum Qty Discount is Applied to] = 1
   * [!UICONTROL Discount Qty Step (Buy X)] = 1
   * Wenden Sie die Regel nur auf die Artikel im Warenkorb an, die den folgenden Bedingungen entsprechen: Die Menge im Warenkorb ist 1
2. Fügen Sie ein Produkt mit [!UICONTROL Qty] = 2 in den Warenkorb.
3. Überprüfen Sie die Warenkorbpreise.

<u>Erwartete Ergebnisse</u>:

Die Regel wird nicht angewendet, da die Menge der Produkte im Warenkorb *2* beträgt.

<u>Tatsächliche Ergebnisse</u>:

Der Rabatt wird angewendet.

<u> Nach der Patch-Installation sind zusätzliche Schritte erforderlich</u>:

Nach der Anwendung des Patches müssen die Warenkorbregelbedingungen, die das Attribut *Menge* verwenden, entfernt und erneut hinzugefügt werden.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
