---
title: 'ACSD-51892: Leistungsproblem, bei dem Konfigurationsdateien mehrmals geladen werden'
description: Wenden Sie den ACSD-51892-Patch an, um das Leistungsproblem von Adobe Commerce zu beheben, bei dem Konfigurationsdateien während der Bereitstellung mehrmals geladen werden.
feature: Observability
role: Admin
exl-id: ef3d3b85-b6a0-4037-95c0-e84125fa9088
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4239b8a6-e74f-567d-a7a5-b98b9ead0ea4
    internal-label: Observability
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
# ACSD-51892: Leistungsproblem, bei dem Konfigurationsdateien mehrmals geladen werden

Mit dem Patch „ACSD-51892“ wird das Leistungsproblem behoben, das durch das Laden der Dateien `app/etc/env.php` und `app/etc/config.php` jedes Mal auftritt, wenn auf die Konfigurationswerte der Bereitstellung in einer einzigen Anfrage zugegriffen wird. Das übermäßige Lesen von Dateien belastet das System, was zu einer Verschlechterung der Gesamtleistung führt. Dieser Patch ist verfügbar, wenn [!DNL Quality Patches Tool (QPT)] 1.1.33 installiert ist. Die Patch-ID ist ACSD-51892. Beachten Sie, dass das Problem in Adobe Commerce 2.4.6-p2 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Es gibt ein Leistungsproblem, bei dem die Konfigurationsdateien mehrmals geladen werden.

<u>Schritte zur Reproduktion</u>:

1. Führen Sie eine Bereitstellung oder ein Upgrade auf Adobe Commerce 2.4.6 oder höher durch.
1. Überprüfen Sie die Dateisystemprotokolle auf den Zugriff auf Dateien `app/etc/env.php` und `app/etc/config.php`, während die Bereitstellung ausgeführt wird.

<u>Erwartete Ergebnisse</u>:

Die Bereitstellung ist innerhalb des regulären Zeitraums erfolgreich.

<u>Tatsächliche Ergebnisse</u>:

* Die Server haben Schwierigkeiten, auf die von Ihnen eingegebenen Befehle zu reagieren. Dies führt zum *Fehler 503 Zeitüberschreitung nach dem ersten Byte* beim Zugriff auf die Website.
* Es gibt mehrere Einträge in den Protokolldateien mit Zugriff auf die Dateien `app/etc/env.php` und `app/etc/config.php`.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
