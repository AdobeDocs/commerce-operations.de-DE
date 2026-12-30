---
title: 'ACSD-48570: Problem mit dem Link zum Zurücksetzen des Admin-Kennworts beim Speichern des Codes in der URL wird behoben'
description: Wenden Sie den Patch „ACSD-48570“ an, um das Adobe Commerce-Problem zu beheben, bei dem die Seite „Kennwort zurücksetzen“ nicht über den Link „Admin-Kennwort zurücksetzen“ aufgerufen werden konnte, wenn die Konfiguration [!UICONTROL Add Store Code to URLs] aktiviert war.
feature: Security, User Account
role: Admin, Developer
exl-id: 049a82ff-80e3-46a1-8472-ac74de0e365f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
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
source-wordcount: '383'
ht-degree: 0%
---
# ACSD-48570: Problem mit dem Link zum Zurücksetzen des Admin-Kennworts beim Speichern des Codes in der URL wird behoben

Der Patch von ACSD-48570 zur Behebung des Adobe Commerce-Problems, dass die Seite „Kennwort zurücksetzen“ nicht über den Link „Admin-Zurücksetzen-Kennwort“ aufgerufen werden konnte, wenn die Konfiguration *[!UICONTROL Add Store Code to URLs]* aktiviert war. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-48570. Beachten Sie, dass das Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Wenn die Einstellung **[!UICONTROL Add Store Code to URLs]** aktiviert ist, funktioniert die Funktion zum Zurücksetzen des Administratorkennworts nicht ordnungsgemäß.
Nachdem ein Administrator bzw. eine Administratorin das Zurücksetzen des Kennworts angefordert und in der E-Mail auf den Wiederherstellungs-Link geklickt hat, wird er/sie zur Anmeldeseite weitergeleitet oder erhält einen 404-Fehler, anstatt zum Formular zum Zurücksetzen des Kennworts weitergeleitet zu werden. Dadurch wird verhindert, dass Administratoren ihre Konten ohne manuelles Eingreifen wiederherstellen können.

<u>Schritte zur Reproduktion</u>:

1. Aktivieren Sie die Konfiguration für **[!UICONTROL Add Store Code to URLs]** unter **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Web]** > **[!UICONTROL URL Options]**.
1. Melden Sie sich im Admin-Bedienfeld ab und klicken Sie auf den Link **[!UICONTROL Forgot your password?]** auf der Admin-Anmeldeseite.
1. Geben Sie die E-Mail-Adresse des Admin-Benutzers ein, übergeben Sie das Captcha und klicken Sie auf **[!UICONTROL Retrieve Password]**.
1. Öffnen Sie die E-Mail zum Zurücksetzen des Kennworts und klicken Sie auf den Link zur Kennwortwiederherstellung .

<u>Erwartete Ergebnisse</u>:

Das Formular zum Zurücksetzen des Kennworts sollte angezeigt werden.

<u>Tatsächliche Ergebnisse</u>:

Die Anmeldeseite oder eine 404-Fehlerseite wird anstelle des Formulars zum Zurücksetzen des Passworts angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
