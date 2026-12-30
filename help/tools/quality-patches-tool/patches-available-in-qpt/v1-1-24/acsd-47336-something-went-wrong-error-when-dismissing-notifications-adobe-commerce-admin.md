---
title: 'ACSD-47336: [!UICONTROL Something went wrong]-Fehler beim Verwerfen von Benachrichtigungen in Adobe Commerce Admin'
description: Wenden Sie den Patch „ACSD-47336“ an, um das Adobe Commerce-Problem zu beheben, bei dem beim Verwerfen von Benachrichtigungen in der Admin [!DNL Commerce] der Fehler [!UICONTROL Something went wrong] angezeigt wird.
feature: Admin Workspace
role: Admin
exl-id: da0c0119-6720-493f-a278-d573ed898a63
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '303'
ht-degree: 0%
---
# ACSD-47336: _[!UICONTROL Something went wrong]_-Fehler beim Verwerfen von Benachrichtigungen in Adobe Commerce Admin

Mit dem Patch „ACSD-47336“ wird das Problem behoben, dass beim Verwerfen von Benachrichtigungen in der Admin [!DNL Commerce] der Fehler _[!UICONTROL Something went wrong]_&#x200B;angezeigt wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 installiert ist. Die Patch-ID ist ACSD-47336. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden): 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden): 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der/die Benutzende sieht beim Verwerfen von Benachrichtigungen in der [!DNL Commerce] Admin einen Fehler _[!UICONTROL Something went wrong]_.

<u>Schritte zur Reproduktion</u>:

1. Führen Sie einen Massenvorgang durch (z. B. eine Massenaktualisierung von Produktattributen aus dem Produktraster).
1. Schließen Sie den Vorgang ab (z. B. Ausführen von `bin/magento queue:consumer:start product_action_attribute.update`).
1. Aktualisieren Sie die Admin-Seite [!DNL Commerce], erweitern Sie den Abschnitt Admin-Benachrichtigung und klicken Sie auf den Link **[!UICONTROL Dismiss All Completed Tasks]**.

<u>Erwartete Ergebnisse</u>:

Der Fehler _[!UICONTROL Something went wrong]_&#x200B;sollte beim Löschen der abgeschlossenen Aufgaben nicht angezeigt werden.

<u>Tatsächliche Ergebnisse</u>:

Der Fehler _[!UICONTROL Something went wrong]_&#x200B;wird angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
