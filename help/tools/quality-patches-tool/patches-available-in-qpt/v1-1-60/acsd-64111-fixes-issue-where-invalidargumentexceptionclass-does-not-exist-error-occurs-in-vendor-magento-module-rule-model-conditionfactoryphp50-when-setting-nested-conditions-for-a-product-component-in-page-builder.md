---
title: 'ACSD-64111: Behebt den Fehler *InvalidArgumentException: Class does not exist* beim Festlegen verschachtelter Bedingungen für eine Produktkomponente in [!DNL Page Builder]'
description: Wenden Sie den Patch ACSD-64111 an, um das Adobe Commerce-Problem zu beheben, bei dem das Hinzufügen einer Bedingungskombination zu einer Produkt-Widget-Bedingung in Page Builder eine InvalidArgumentException auslöst, da die Klasse in vendor/magento/module-rule/Model/ConditionFactory.php nicht vorhanden ist.
feature: Products, Page Builder
role: Admin, Developer
exl-id: dc39c65b-fb78-4105-b0e8-92a78b49adaf
type: Troubleshooting
source-git-commit: 4e4eca3fd920327645823f94f8ab072a7599e9ab
workflow-type: tm+mt
source-wordcount: '398'
ht-degree: 0%
---
# ACSD-64111: Behebt den Fehler *InvalidArgumentException: Class does not exist* beim Festlegen verschachtelter Bedingungen für eine Produktkomponente in [!DNL Page Builder]

Der Patch „ACSD-64111“ behebt das Problem, dass der Fehler *InvalidArgumentException: Class does not exist* in `vendor/magento/module-rule/Model/ConditionFactory.php:50` auftritt, wenn verschachtelte Bedingungen für eine Produktkomponente in [!DNL Page Builder] festgelegt werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.60 installiert ist. Die Patch-ID ist ACSD-64111. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen


* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p4

>[!NOTE]
>
>Der Patch könnte mit neuen [!DNL Quality Patches Tool] Versionen auch für andere Versionen gelten. Um zu überprüfen, ob der Patch mit Ihrer Adobe Commerce-Version kompatibel ist, aktualisieren Sie das Paket `magento/quality-patches` auf die neueste Version und überprüfen Sie die Kompatibilität auf der Seite [[!DNL Quality Patches Tool]: Nach Patches suchen](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de). Verwenden Sie die Patch-ID als Suchbegriff, um den Patch zu finden.

## Problem

Fehler *InvalidArgumentException: Klasse existiert nicht in /app/&lt;project id\>/vendor/magento/module-rule/Model/ConditionFactory.php* wird beim Hinzufügen von *[!UICONTROL Conditions Combination]* in der [!DNL Page Builder] Produkt-Widget-Bedingung ausgelöst.

<u>Schritte zur Reproduktion</u>:

1. Melden Sie sich beim Adobe Commerce-Administrator an.
1. Navigieren Sie zu **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]**.
1. Fügen Sie eine neue Seite hinzu (oder bearbeiten Sie eine vorhandene Seite).
1. Erweitern Sie den Abschnitt **[!UICONTROL Content]** und klicken Sie auf **[!UICONTROL Edit with Page Builder]**.
1. Fügen Sie eine neue Zeile und dann das Widget **[!UICONTROL Products]** hinzu.
1. Konfigurieren des Widgets **[!UICONTROL Products]**.
1. Wählen Sie **[!UICONTROL Condition]** unter **[!UICONTROL Select Products By]** aus.
1. Fügen Sie eine neue Bedingung hinzu und wählen Sie **[!UICONTROL Conditions Combination]** aus dem Dropdown-Menü aus.

<u>Erwartete Ergebnisse</u>:

Keine Fehler in den Protokollen.

<u>Tatsächliche Ergebnisse</u>:

Die folgende Ausnahme wird in den Protokollen aufgezeichnet:

*report.CRITICAL: InvalidArgumentException: Klasse ist in vendor/magento/module-rule/Model/ConditionFactory.php:50* nicht vorhanden

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
