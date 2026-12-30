---
title: 'ACSD-61553: [!UICONTROL Cart Price Rule] wird falsch berechnet, wenn mehrere Rabatte mit unterschiedlichen Prioritäten angewendet werden'
description: Wenden Sie den Patch ACSD-61553 an, um das Problem mit Adobe Commerce zu beheben, bei dem [!UICONTROL Cart Price Rule] falsch berechnet wird, wenn mehrere Rabatte mit unterschiedlichen Prioritäten angewendet werden.
feature: Shopping Cart, Price Rules
role: Admin, Developer
exl-id: 0fb7a988-d391-49e5-a59d-62315a16132c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '436'
ht-degree: 0%
---
# ACSD-61553: [!UICONTROL Cart Price Rule] wird falsch berechnet, wenn mehrere Rabatte mit unterschiedlichen Prioritäten angewendet werden

Der Patch ACSD-61553 behebt das Problem, dass [!UICONTROL Cart Price Rule] falsch berechnet wird, wenn mehrere Rabatte mit unterschiedlichen Prioritäten angewendet werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.53 installiert ist. Die Patch-ID ist ACSD-61553. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.8 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p8

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

[!UICONTROL Cart Price Rule] wird falsch berechnet, wenn mehrere Rabatte mit unterschiedlichen Prioritäten angewendet werden.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein einfaches Produkt mit einem Preis von 9.000 $.
1. Erstellen Sie eine [!UICONTROL Cart Price Rule]: Regel A mit einem festen Rabatt von 700 $ ohne Bedingungen und ohne Verwerfen der nachfolgenden Regeln.
1. Erstellen Sie eine weitere [!UICONTROL Cart Price Rule]: Regel B mit einem festen Rabatt von 1.000 $ ohne Bedingungen und ohne Verwerfen der nachfolgenden Regeln.
1. Fügen Sie das Produkt mit der Menge 13 in den Warenkorb.
1. Aktualisieren Sie die Regeln mit einem der folgenden Szenarien:

   Szenario 01

       Regel A
     Priorität: 1
     Maximaler Mengenrabatt wird angewendet auf: 1
     
     Regel B
     Priorität: 0
     Maximaler Mengenrabatt wird angewendet auf: 0
   
   Szenario 02

       Regel A
     Priorität: 0
     Maximaler Mengenrabatt wird angewendet auf: 0
     
     Regel B
     Priorität: 1
     Maximaler Mengenrabatt wird angewendet auf: 1
   
   Szenario 03

       Regel A
     Priorität: 0
     Maximaler Mengenrabatt wird angewendet auf: 0
     
     Regel B
     Priorität: 0
     Maximaler Mengenrabatt wird angewendet auf: 1
   
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Update Shopping Cart]**, um die Rabatte neu zu berechnen.

<u>Erwartete Ergebnisse</u>:

Der folgende Gesamtrabatt wird für verschiedene Szenarien angezeigt:

    Szenario 01: $13.700
    Szenario 02: $10.100
    Szenario 03: $10.100

<u>Tatsächliche Ergebnisse</u>:

In allen drei Szenarien beträgt der Gesamtrabatt 9.000 US-Dollar.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
