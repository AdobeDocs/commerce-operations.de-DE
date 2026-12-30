---
title: 'ACSD-51528: Unterschiedliches Verhalten bei der Formatierung von snake_case'
description: Wenden Sie den Patch ACSD-51528 an, um das Adobe Commerce-Problem zu beheben, bei dem es unterschiedliche Verhaltensweisen bei der Formatierung von snake_case gibt.
feature: Variables
role: Admin
exl-id: 5f2add4b-8209-47a7-bfbd-cc434a050f0f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
subfeature_v2:
  - id: 2191e157-828a-5358-ad69-ebcaa8402915
    internal-label: Variables
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-51528: Unterschiedliches Verhalten bei der Formatierung von snake_case

Der Patch ACSD-51528 behebt unterschiedliche Verhaltensweisen bei der Formatierung von snake_case. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.32 installiert ist. Die Patch-ID ist ACSD-51528. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die verschiedenen Verhaltensweisen bei der Formatierung von snake_case.

<u>Schritte zur Reproduktion</u>:

1. Testen Sie die Funktion `\Magento\Framework\Api\DataObjectHelper::populateWithArray` mit einer Vielzahl verschiedener Eigenschaftsnamen.
1. Eigenschaften mit Namen wie *NewPName* sollten in *new_p_name* umgewandelt werden, stattdessen werden sie in *new_pname* umgewandelt.
1. Außerdem wird bei Verwendung der Funktion *getNewPName* im Objekt *null* zurückgegeben, da das *abstrakte Modell* den Aufruf korrekt in *new_p_name* umwandelt, wodurch beide Funktionen miteinander inkompatibel werden.

<u>Erwartete Ergebnisse</u>

Die Funktion **[!UICONTROL populateWithArray]** sollte die Objekteigenschaften korrekt in snake_case umwandeln, sodass sie mit den **[!DNL AbstractModel's]** `Getters` und `Setters` kompatibel ist.

<u>Tatsächliche Ergebnisse</u>

Bei Verwendung der Funktion **[!UICONTROL populateWithArray]** führen alle Objekteigenschaften, die zwei oder mehr Großbuchstaben in einer Zeile im Namen enthalten, dazu, dass die snake_case-Transformation im endgültigen Daten-Array falsch ist.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
