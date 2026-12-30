---
title: 'ACSD-51230: Geschenkkartenkonto wird gelöscht'
description: Wenden Sie den Patch ACSD-51230 an, um das Adobe Commerce-Problem zu beheben, bei dem das Geschenkkartenkonto gelöscht wird, wenn die teilweise Rückerstattung eines einfachen Produkts aus einer Bestellung verarbeitet wird.
feature: Customer Service, Gift, Marketing Tools
role: Admin
exl-id: a4aed574-3908-42e0-ac32-911f61b44995
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4fc0a729-4349-5307-bd06-1b4bfbaf5d0c
    internal-label: Gift
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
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
source-wordcount: '381'
ht-degree: 0%
---
# ACSD-51230: Geschenkkartenkonto wird gelöscht

Der Patch ACSD-51230 behebt das Problem, dass das Geschenkkartenkonto gelöscht wird, wenn die teilweise Rückerstattung eines einfachen Produkts aus einer Bestellung verarbeitet wird. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.32 installiert ist. Die Patch-ID ist ACSD-51230. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Das Geschenkgutscheinkonto wird gelöscht, wenn die teilweise Rückerstattung eines einfachen Produkts aus einer Bestellung verarbeitet wird.

<u>Schritte zur Reproduktion</u>:

1. Bestellung mit einer *Geschenkkarte* und einem *einfachen Produkt* erstellen (z. B. *hinzufügen: SKU: GI000XX000XXX PC046CP042076, SKU:*) - (alle Zahlungs- und Versandmethoden funktionieren).
1. Rechnung der Bestellung.
1. Navigieren Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL Gift Card accounts]**. Für die Geschenkkarte wird ein Konto erstellt.
1. Wechseln Sie jetzt zu **[!UICONTROL Order]** und erstellen Sie eine **[!UICONTROL Credit Memo]**.
1. Ändern Sie die Menge für die *Geschenkkarte* auf 0 und aktualisieren Sie sie. Dadurch wird eine teilweise Rückerstattung für das *einfache Produkt* erstellt.
1. Klicken Sie auf **[!UICONTROL Refund]**.
1. Aktualisieren Sie nun **[!UICONTROL Marketing]** > **[!UICONTROL Gift Card accounts]**. Das neu erstellte Konto wird gelöscht.

<u>Erwartete Ergebnisse</u>

Das Geschenkkartenkonto kann verwendet werden, da die Rückerstattung für die Geschenkkarte nicht erstellt wurde.

<u>Tatsächliche Ergebnisse</u>

Das Geschenkkartenkonto wird gelöscht und die Geschenkkarte wird nicht zurückerstattet.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
