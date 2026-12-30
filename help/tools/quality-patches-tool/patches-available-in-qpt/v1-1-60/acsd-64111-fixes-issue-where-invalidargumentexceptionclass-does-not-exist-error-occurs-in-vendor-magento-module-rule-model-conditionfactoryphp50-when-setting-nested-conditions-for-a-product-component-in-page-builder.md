---
title: 'ACSD-64111: Behebt den Fehler *InvalidArgumentException: Class does not exist* beim Festlegen verschachtelter Bedingungen für eine Produktkomponente in [!DNL Page Builder]'
description: Wenden Sie den Patch ACSD-64111 an, um das Adobe Commerce-Problem zu beheben, bei dem das Hinzufügen einer Bedingungskombination zu einer Produkt-Widget-Bedingung in Page Builder eine InvalidArgumentException auslöst, da die Klasse in vendor/magento/module-rule/Model/ConditionFactory.php nicht vorhanden ist.
feature: Products, Page Builder
role: Admin, Developer
exl-id: dc39c65b-fb78-4105-b0e8-92a78b49adaf
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '339'
ht-degree: 0%
---
# ACSD-64111: Behebt den Fehler *InvalidArgumentException: Class does not exist* beim Festlegen verschachtelter Bedingungen für eine Produktkomponente in [!DNL Page Builder]

Der Patch „ACSD-64111“ behebt das Problem, dass der Fehler *InvalidArgumentException: Class does not exist* in `vendor/magento/module-rule/Model/ConditionFactory.php:50` auftritt, wenn verschachtelte Bedingungen für eine Produktkomponente in [!DNL Page Builder] festgelegt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.60 installiert ist. Die Patch-ID ist ACSD-64111. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen


* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Fehler *InvalidArgumentException: Klasse existiert nicht in /app/&lt;project id\>/vendor/magento/module-rule/Model/ConditionFactory.php* wird beim Hinzufügen von *[!UICONTROL Conditions Combination]* in der [!DNL Page Builder] Produkt-Widget-Bedingung ausgelöst.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich beim Adobe Commerce-Administrator an.
1. Navigieren Sie zu **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]**.
1. Fügen Sie eine neue Seite hinzu (oder bearbeiten Sie eine vorhandene Seite).
1. Erweitern Sie den Abschnitt **[!UICONTROL Content]** und klicken Sie auf **[!UICONTROL Edit with Page Builder]**.
1. Fügen Sie eine neue Zeile und dann das Widget **[!UICONTROL Products]** hinzu.
1. Konfigurieren des Widgets **[!UICONTROL Products]**.
1. Select die **[!UICONTROL Condition]** unter **[!UICONTROL Select Products By]**.
1. Fügen Sie eine neue Bedingung hinzu und wählen Sie **[!UICONTROL Conditions Combination]** aus dem Dropdown-Menü aus.

<u>Erwartete Ergebnisse</u>:

Keine Fehler in den Protokollen.

<u>Tatsächliche Ergebnisse</u>:

Die folgende Ausnahme wird in den Protokollen aufgezeichnet:

*report.CRITICAL: InvalidArgumentException: Klasse ist in vendor/magento/module-rule/Model/ConditionFactory.php:50* nicht vorhanden

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
