---
title: 'ACSD-63574: Das Hinzufügen der [!UICONTROL Bundle Product]-Auflistung zum Block über [!DNL Page Builder] führt zu einem Fehler'
description: Wenden Sie den Patch ACSD-63574 an, um das Adobe Commerce-Problem zu beheben, bei dem das Hinzufügen von **[!UICONTROL Bundle Product]** mit den Optionen „Checkbox“ oder „Multi-Select" zu einem Block über [!DNL Page Builder] zu einem Fehler führt.
feature: Page Builder, Page Content
role: Admin, Developer
exl-id: bb56c0c2-e094-4173-8260-da154df79748
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '352'
ht-degree: 0%
---
# ACSD-63574: Das Hinzufügen der [!UICONTROL Bundle Product]-Auflistung zum Block über [!DNL Page Builder] führt zu einem Fehler

Der Patch „ACSD-63574“ behebt das Problem, dass das Hinzufügen von **[!UICONTROL Bundle Product]** mit `Checkbox`- oder `Multi Select`-Optionen zu einem Block über [!DNL Page Builder] zu einem Fehler führt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 installiert ist. Die Patch-ID ist ACSD-63574. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4-p10

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.4-p11

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Hinzufügen von **[!UICONTROL Bundle Product]** zu einem Block mithilfe von [!DNL Page Builder] funktioniert die Vorschau des Produkt-Widgets nicht mehr und zeigt die Fehlermeldung *Beim Generieren dieses Inhalts ist leider ein Fehler aufgetreten*. Dieses Problem tritt insbesondere auf, wenn das Produkt-Bundle `Checkbox` oder `Multi Select` Optionstypen enthält und `indexer dimension mode` auf `website_and_customer_group` gesetzt ist. Das Ausnahmenprotokoll zeigt den folgenden Fehler an:

```yaml
report.CRITICAL: PDOException: SQLSTATE[42S02]: Base table or view not found: 1146 Table 'db_name.catalog_product_index_price_cg0_ws0' doesn't exist in /home/vendor/magento/framework/DB/Statement/Pdo/Mysql.php:90
```

<u>Schritte zur Reproduktion</u>:

1. Navigieren Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]**.
1. Erweitern Sie im linken Bereich **[!UICONTROL Catalog]** und wählen Sie **[!UICONTROL Catalog]** aus den unten stehenden Optionen.
1. Scrollen Sie nach unten zum Abschnitt **[!UICONTROL Price]** und legen Sie **[!UICONTROL Catalog Price Scope]** auf **[!UICONTROL Global]** fest.
1. `Indexer dimension mode` mithilfe des folgenden Befehls auf `website_and_customer_group` setzen:

   `bin/magento indexer:set-dimensions-mode catalog_product_price website_and_customer_group`

1. Erstellen Sie eine **[!UICONTROL Bundle Product]** mit dem Bundle-Optionstyp `Checkbox` oder `Multi Select` und weisen Sie das Produkt einer Kategorie zu.
1. Navigieren Sie zu **[!UICONTROL Content]** > **[!UICONTROL Blocks]** > **[!UICONTROL Edit Content with Page Builder]**.
1. Select : Die Kategorie, der das erstellte Produkt zugewiesen ist, und versuchen Sie es mit **[!UICONTROL Save]**.

<u>Erwartete Ergebnisse</u>:

Produkt ohne Fehler hinzugefügt.

<u>Tatsächliche Ergebnisse</u>:

Ein Produkt kann nicht über [!DNL Page Builder] hinzugefügt werden, wenn der Optionstyp **[!UICONTROL Bundle Product]** `Checkbox` oder `Multi Select` und `indexer dimension mode` auf `website_and_customer_group` festgelegt ist. Es wird der Fehler ausgegeben: *Beim Generieren dieses Inhalts ist leider ein Fehler aufgetreten*.


## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
