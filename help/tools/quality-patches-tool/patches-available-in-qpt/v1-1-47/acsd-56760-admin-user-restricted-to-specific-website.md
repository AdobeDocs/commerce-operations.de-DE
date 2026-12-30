---
title: 'ACSD-56760: Admin-Benutzende sind auf eine bestimmte Website beschränkt und können keine Produkte sortieren oder hinzufügen'
description: Wenden Sie den Patch ACSD-56760 an, um das Adobe Commerce-Problem zu beheben, bei dem der Admin-Benutzer, der auf eine bestimmte Website beschränkt ist und keine neuen Produkte innerhalb einer Kategorie sortieren oder hinzufügen kann, falls der Webstore eine eigene Stammkategorie hat.
role: Admin
exl-id: 2d75164e-c463-4e1a-aa6f-f420dbe0aaeb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 0%
---
# ACSD-56760: Admin-Benutzende sind auf eine bestimmte Website beschränkt und können keine Produkte sortieren oder hinzufügen

Mit dem Patch ACSD-56760 wird das Problem behoben, dass der Admin-Benutzer, der auf eine bestimmte Website beschränkt ist und keine neuen Produkte innerhalb einer Kategorie sortieren oder hinzufügen kann, falls der Webstore eine eigene Stammkategorie hat. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.47 installiert ist. Die Patch-ID ist ACSD-56760. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8-beta1 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der Admin-Benutzer, der auf eine bestimmte Website beschränkt ist und keine neuen Produkte innerhalb einer Kategorie sortieren oder hinzufügen kann, falls der Webstore eine eigene Stammkategorie hat.

<u>Schritte zur Reproduktion</u>:

1. *2* Websites erstellen.
1. Erstellen Sie eine **[!UICONTROL restricted admin user]** mit Zugriff nur auf die *1*-Website.
1. Melden Sie sich als **[!UICONTROL restricted admin user]** an und versuchen Sie, die Produktpositionen in einer Kategorie zu ändern.

*Fall 1*:

* *2* Stores.
* *2* Stammkategorien, wobei jede Website ihrem eigenen Kategoriestamm zugewiesen ist.

*Fall 2*:

* *2* Stores.
* Beide Websites haben nur eine Stammkategorie von *1*.

<u>Erwartete Ergebnisse</u>:

* *Fall 1*: Der Admin mit Zugriffsbeschränkung sollte in der Lage sein, Produkte innerhalb der verfügbaren Kategorie zu sortieren.
* *Fall 2*: Der Admin mit Zugriffsbeschränkung kann Produkte nicht innerhalb der verfügbaren Kategorie sortieren, da dies sich auch auf den eingeschränkten Store auswirkt.

<u>Tatsächliche Ergebnisse</u>:

* *Fall 1*: Der Administrator mit Zugriffsbeschränkung kann Produkte innerhalb der verfügbaren Kategorie nicht sortieren.
* *Fall 2*: Der eingeschränkte Administrator kann Produkte innerhalb der verfügbaren Kategorie sortieren, was sich auf die eingeschränkten Stores auswirkt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
