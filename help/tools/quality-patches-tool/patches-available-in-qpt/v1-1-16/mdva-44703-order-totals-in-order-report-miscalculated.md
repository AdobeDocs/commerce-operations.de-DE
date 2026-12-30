---
title: 'MDVA-44703: Die Bestellsummen im Bericht „Bestellungen“ sind falsch berechnet'
description: Der Patch MDVA-44703 behebt das Problem, dass die Bestellsummen im Bericht Bestellungen für den Benutzer mit eingeschränkten Administratorrechten falsch berechnet werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.16 installiert ist. Die Patch-ID lautet MDVA-44703. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.
feature: Orders
role: Admin
exl-id: bdd38ba6-f282-4026-8f65-b76543859123
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '405'
ht-degree: 0%
---
# MDVA-44703: Die Bestellsummen im Bericht „Bestellungen“ sind falsch berechnet

Der Patch MDVA-44703 behebt das Problem, dass die Bestellsummen im Bericht Bestellungen für den Benutzer mit eingeschränkten Administratorrechten falsch berechnet werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.16 installiert ist. Die Patch-ID lautet MDVA-44703. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.6 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.3 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Bestellsummen im Bericht „Bestellungen“ sind für den eingeschränkten Admin-Benutzer falsch berechnet.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine zusätzliche Website mit zwei Stores.
1. Erstellen Sie einen Benutzer mit eingeschränktem Administratorzugriff, der nur auf die neue Website zugreifen darf.
1. Melden Sie sich als eingeschränkter Admin-Benutzer an.
1. Erstellen Sie zwei Bestellungen mit unterschiedlichen Gesamtwerten, eine für jeden neuen Store.
1. Erstellen Sie Rechnungen für die Bestellungen.
1. Wechseln Sie zu **Berichte** > **Verkauf** und öffnen Sie den Bericht zu **Bestellungen**.
1. Statistiken aktualisieren.
1. Siehe den Bericht für jeden Shop.

<u>Erwartete Ergebnisse</u>:

Die Verkaufssummen entsprechen dem Bestellbetrag jedes Geschäfts.

<u>Tatsächliche Ergebnisse</u>:

Die aggregierte Verkaufssumme für die gesamte Website wird für jeden Shop angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
