---
title: 'ACP2E-3977: Feld [!UICONTROL Cap Reward Points Balance At] darf nicht leer gelassen werden'
description: Wenden Sie den Patch ACP2E-3977 an, um das Adobe Commerce-Problem zu beheben, bei dem das Feld **[!UICONTROL Cap Reward Points Balance At]** beim Festlegen des Felds **[!UICONTROL Rewards Points Balance Redemption Threshold]** nicht leer gelassen werden konnte, was einen Validierungsfehler verursachte.
feature: Configuration, Rewards
role: Admin, Developer
type: Troubleshooting
exl-id: 5275911f-4f8c-4b37-af11-24ceb69406c9
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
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
source-wordcount: '264'
ht-degree: 0%
---
# ACP2E-3977: Feld **[!UICONTROL Cap Reward Points Balance At]** darf nicht leer gelassen werden

Der Patch ACP2E-3977 behebt das Problem, dass Feld **[!UICONTROL Cap Reward Points Balance At]** nicht leer gelassen werden kann, selbst wenn es zulässig sein sollte. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 installiert ist. Die Patch-ID lautet ACP2E-3977. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p10

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Bei **[!UICONTROL Cap Reward Points Balance At]** leeren Triggern wird ein Validierungsfehler ausgegeben, obwohl die Begrenzung deaktiviert werden sollte, wenn sie leer gelassen wird.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Reward points]**.
1. Satz **[!UICONTROL Rewards Points Balance Redemption Threshold]** = *30*.
1. **[!UICONTROL Cap Reward Points Balance At]** leer lassen.
1. Speichern.

<u>Erwartete Ergebnisse</u>:

Ein leerer Wert für **[!UICONTROL Cap Reward Points Balance At]** ist zulässig und deaktiviert die Einschränkung.

<u>Tatsächliche Ergebnisse</u>:

*Der Punktestand für die Obergrenze ist ungültig. Der Saldo muss eine positive Zahl sein oder leer bleiben. Überprüfen und erneut versuchen.* Der Fehler wird angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
