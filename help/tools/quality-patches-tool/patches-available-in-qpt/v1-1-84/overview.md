---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.84'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.84 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T15:05:17.219Z'
TQID: 'https://experienceleague.adobe.com/MxaHYFhQIXXxzf-kUp4BgJ9hYunfk4I9FoPGPG3-rrQ'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.84

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.84 verfügbaren Patches behoben wurden.

QPT v1.1.84 enthält die folgenden Patches:

1. **[ACP2E-5005](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5005.md)**: Es wird ein Problem behoben, bei dem die Menge einer Bundle-Produktoption in einem verhandelbaren Angebot auf ihren vorherigen Wert zurückgesetzt wird, wenn das Bundle-Produkt in der Admin neu konfiguriert und die Menge bearbeitet wird.
1. **[ACP2E-4913](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-4913.md)**: Behebt das Problem, dass Versand- und Rechnungsvorgänge aufgrund eines Deadlocks fehlschlagen.
1. **[ACP2E-5009](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5009.md)**: Es wurde ein Problem behoben, bei dem bei der Datenmigration von Magento Open Source zu Adobe Commerce geplante Designänderungen für Kategorien und geplante Produktaktualisierungen für **[!UICONTROL Special Price]** nicht korrekt migriert wurden, wodurch einige geplante Aktualisierungen während der Migration fehlten oder übersprungen wurden und die Migrationsleistung verbessert wurde.
1. **[ACP2E-5017](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5017.md)**: Es wurde ein Problem behoben, bei dem die Abfrage des Kunden `role` über GraphQL den *internen Server-Fehler* zurückgibt, wenn der Kunde keinem Unternehmen zugewiesen wurde.
1. **[ACP2E-5029](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5029.md)**: Es wurde ein Problem behoben, bei dem Änderungen an Katalogpreisregeln erst dann in **[!DNL Live Search]** angezeigt wurden, wenn eine manuelle Resynchronisierung durchgeführt wurde.
1. **[ACP2E-5027](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5027.md)**: Behebt das Problem, dass Indexer in einer Schleife stecken bleiben und die Neuindizierung nicht abgeschlossen werden kann, wenn die Dateisperrung aktiviert ist.
1. **[ACP2E-5041](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5041.md)**: Es wurde ein Problem behoben, durch das beim Speichern eines Produkts während eines geplanten Updates die Storefront nach dem Ende des Updates veranlasst wurde, den regulären Preis anstelle des **[!UICONTROL Special Price]** anzuzeigen.
1. **[ACP2E-5009](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5009.md)**: Es wurde ein Problem behoben, bei dem bei der Datenmigration von Magento Open Source zu Adobe Commerce geplante Designänderungen für Kategorien und geplante Produktaktualisierungen für **[!UICONTROL Special Price]** nicht korrekt migriert wurden, wodurch einige geplante Aktualisierungen während der Migration fehlten oder übersprungen wurden und die Migrationsleistung verbessert wurde.
1. **[ACP2E-5017](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5017.md)**: Es wurde ein Problem behoben, bei dem die Abfrage des Kunden `role` über GraphQL den *internen Server-Fehler* zurückgibt, wenn der Kunde keinem Unternehmen zugewiesen wurde.
1. **[ACP2E-5027](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5027.md)**: Behebt das Problem, dass Indexer in einer Schleife stecken bleiben und die Neuindizierung nicht abgeschlossen werden kann, wenn die Dateisperrung aktiviert ist.
1. **[ACP2E-5041](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5041.md)**: Es wurde ein Problem behoben, durch das beim Speichern eines Produkts während eines geplanten Updates die Storefront nach dem Ende des Updates veranlasst wurde, den regulären Preis anstelle des **[!UICONTROL Special Price]** anzuzeigen.
1. **[ACP2E-5183](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5183.md)**: Behebt das Problem, dass die Bereitstellung statischer Inhalte in PHP 8.5 beim Kompilieren einer `LESS`-Datei, die die `@magento_import`-Direktive verwendet, fehlschlägt.
1. **[ACP2E-5059](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5059.md)**: Es wird das Problem behoben, dass Kundinnen und Kunden doppelte Auftragsbestätigungs-E-Mails für dieselbe Bestellung erhalten.
1. **[ACP2E-5122](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5122.md)**: Es wurde das Problem behoben, dass behandelte Fehler von GraphQL-Anfragen für den Warenkorb fälschlicherweise als Anwendungsfehler in Ausnahmeprotokollen aufgezeichnet wurden.
1. **[ACP2E-5143](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5143.md)**: Es wird das Problem behoben, dass die GraphQL-`route`-Abfrage vollen CMS-Seiteninhalt rendert, wenn nur Routing-Metadaten angefordert werden, wodurch Datenbankabfragen für CMS-Seiten mit Page Builder-Widgets zunehmen.
1. **[ACP2E-5242](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5242.md)**: Es wurde ein Problem behoben, bei dem beim Überprüfen der Produktverfügbarkeit beim Hinzufügen von Artikeln zum Warenkorb ein Fehler angezeigt wurde, der angibt, dass die Website nicht gefunden werden kann.
1. **[ACP2E-5263](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5263.md)**: Es wird das Problem behoben, dass das Exportieren von Produkten in eine CSV-Datei gestoppt werden kann, bevor alle Produkte einbezogen werden, was zu einer unvollständigen Datei führt.
1. **[ACP2E-5034](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5034.md)**: Es wurde ein Problem behoben, bei dem die Gesamtsummen bei verhandelbarer Angebotsverwaltung bei der Neuberechnung eines Angebots nach Auswahl einer Versandmethode fälschlicherweise auf *Null* zurückgesetzt wurden, Aktualisierungen der Produktoptionsmengen, die über die Aktion **[!UICONTROL Configure]** in der Admin vorgenommen wurden, verworfen und Rabatte auf Artikelebene, die auf dynamische Preispaketprodukte in Angebots-Zwischensummen angewendet wurden, nicht korrekt wiedergegeben haben.
1. **[AC-15494](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/ac-15494.md)**: Es wird das Problem behoben, bei dem die Produktabfrage Produktnamen mit HTML-Escape-Sonderzeichen anstelle der Originalzeichen zurückgibt.
1. **[ACP2E-4741](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-4741.md)**: Es wird ein Problem behoben, bei dem ein Produkt aus der Storefront verschwindet, nachdem ein mit ihm verknüpftes Produkt als [!UICONTROL Related Product], [!UICONTROL Up-Sell] oder Crosssell gespeichert wurde, während ein nicht standardmäßiger Bestand und eine nicht standardmäßige Quelle verwendet werden.
1. **[ACP2E-5127](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5127.md)**: Es wurde ein Problem behoben, durch das beim Bearbeiten eines Unternehmenskontos in Admin mit einem nicht standardmäßigen Gebietsschema sein **[!UICONTROL Credit Limit]** auf *0* zurückgesetzt wurde.
1. **[ACP2E-5079](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5079.md)**: Es wird ein Problem behoben, bei dem bei der Auswertung eines Kundensegments, das mehreren Websites zugewiesen wurde, nur dann übereinstimmende Kunden von der ersten Website zurückgegeben werden, wenn Kundenkonten global freigegeben werden.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
