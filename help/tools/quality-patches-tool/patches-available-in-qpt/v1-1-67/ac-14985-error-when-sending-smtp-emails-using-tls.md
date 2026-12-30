---
title: 'AC-14985: Fehler beim Senden von SMTP-E-Mails mit TLS'
description: Wenden Sie den AC-14985-Patch an, um das Adobe Commerce-Problem zu beheben, bei dem beim Senden von SMTP-E-Mails (Simple Mail Transfer Protocol) mit Transport Layer Security (TLS) ein Fehler auftritt.
feature: Configuration
role: Admin, Developer
type: Troubleshooting
exl-id: 98d91421-ebfd-4414-ade3-f25d29541874
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-wordcount: '252'
ht-degree: 0%
---
# AC-14985: Fehler beim Senden von SMTP-E-Mails mit TLS

Der AC-14985 Patch behebt ein Problem, bei dem beim Senden von SMTP-E-Mails (Simple Mail Transfer Protocol) mit Transport Layer Security (TLS) ein Fehler auftritt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 installiert ist. Die Patch-ID ist AC-14985. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Senden von E-Mails über SMTP mit aktiviertem TLS tritt ein Fehler auf.

<u>Schritte zur Reproduktion</u>:

1. Richten Sie die SMTP-Konfiguration wie folgt ein:
* Transport: SMTP
* Host: url.to.smtp.host
* Port: 587
* SSL: TLS

<u>Erwartete Ergebnisse</u>:

Die E-Mail wird fehlerfrei gesendet.

<u>Tatsächliche Ergebnisse</u>:

Der folgende Fehler wird angezeigt:

```text
error:1408F10B:SSL routines:ssl3_get_record:wrong version number [] []
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
