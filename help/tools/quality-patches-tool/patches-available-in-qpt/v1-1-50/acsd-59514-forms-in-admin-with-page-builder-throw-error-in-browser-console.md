---
title: 'ACSD-59514: Forms in Admin mit Auslösefehler [!DNL Page Builder] in der Browser-Konsole'
description: Wenden Sie den Patch „ACSD-59514“ an, um das Adobe Commerce-Problem zu beheben, bei dem Formulare in Admin mit [!DNL Page Builder] den Fehler "[!DNL Page Builder] wurde 5 Sekunden gerendert, ohne Sperren freizugeben“ auslösen. nach dem Absenden des Formulars in der Browser-Konsole und Änderungen können nicht gespeichert werden.
feature: Page Builder
role: Admin, Developer
exl-id: 3d1167d2-0a75-48ac-bc31-5bbd3c4a409e
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 0%
---
# ACSD-59514: Forms in Admin mit Auslösefehler [!DNL Page Builder] in der Browser-Konsole

Der Patch „ACSD-59514“ behebt das Problem, dass die Formulare in Admin mit [!DNL Page Builder] den Fehler *[!DNL Page Builder]5 Sekunden lang gerendert haben, ohne Sperren freizugeben.* nach dem Absenden des Formulars in der Browser-Konsole und Änderungen können nicht gespeichert werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 installiert ist. Die Patch-ID ist ACSD-59514. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Forms in Admin mit [!DNL Page Builder] gab den Fehler aus, *[!DNL Page Builder]wurde 5 Sekunden lang gerendert, ohne Sperren freizugeben.* nach dem Absenden des Formulars in der Browser-Konsole und Änderungen können nicht gespeichert werden.

<u>Voraussetzungen</u>:

Adobe Commerce [!DNL Page Builder]-Module sind installiert und aktiviert.

<u>Schritte zur Reproduktion</u>:

1. Öffnen Sie das Admin-Bedienfeld und klicken Sie auf die Schaltfläche [!UICONTROL Content].
1. Select den -Block aus und bearbeiten Sie ihn.
1. Inhalt ändern und auf [!UICONTROL Save] klicken.
1. Öffnen Sie die Konsole und sehen Sie die Fehlermeldung.

<u>Erwartete Ergebnisse</u>:

Der Block wurde gespeichert.

<u>Tatsächliche Ergebnisse</u>:

Der Lader hört nicht auf zu drehen, und der Block wird nicht gespeichert. Der folgende Fehler wird in der Browser-Konsole angezeigt:
*[!DNL Page Builder]wurde 5 Sekunden lang gerendert, ohne Sperren freizugeben.*

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
