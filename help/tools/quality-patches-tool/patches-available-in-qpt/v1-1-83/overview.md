---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.83'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.83 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T16:48:15.315Z'
TQID: 'https://experienceleague.adobe.com/rTNvQABnES3IvNz49L4CsrKnjOllhByskSekJKHgBkE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: 199bc8f1-8ab9-53ea-b630-8844fe65e6aa
    internal-label: Requisition lists
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: c133d64f-71ff-5db7-88f2-8e6f12425fac
    internal-label: Shared catalogs
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '523'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.83

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.83 verfügbaren Patches behoben wurden.

QPT v1.1.83 enthält die folgenden Patches:

1. **[ACP2E-4908](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4908.md)**: Es wurde ein Problem behoben, bei dem große Kataloge zu übermäßiger Speichernutzung in [!DNL Valkey] (oder [!DNL Redis]) führen konnten, da für jedes Produkt in jeder Store-Ansicht separate Layout-Cache-Einträge erstellt wurden.
1. **[AC-17975](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-17975.md)**: Es wurde das Problem behoben, dass CLI-Befehle, Kategoriebearbeitung, Designkonfiguration und AJAX-Kundenanmeldung in Adobe Commerce 2.4.9 fehlschlugen, wenn PHP 8.5 verwendet wird.
1. **[ACP2E-4877](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4877.md)**: Es wurde ein Problem behoben, bei dem mit „Zahlung auf Konto“ aufgegebene Bestellungen nicht in Admin bearbeitet werden konnten, während der Status *Ausstehend* war.
1. **[AC-18096](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18096.md)**: Es wird das Problem behoben, dass Datumsfelder von Sales GraphQL Datumsangaben in einem anderen Format als frühere Versionen zurückgeben, indem das Datumsformat von durch Schrägstrich (/) getrennten Datumsangaben auf durch Bindestriche (-) zurückgesetzt wird.
1. **[AC-18128](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18128.md)**: Es wurde ein Problem behoben, bei dem von GraphQL zurückgegebene Zeitstempel für Bestelldaten und Bestellkommentare falsche Kalenderdaten in nicht englischen Gebietsschemaeinstellungen anzeigen können.
1. **[ACP2E-4838](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4838.md)**: Es wurde das Problem behoben, dass ein Admin-Benutzer mit eingeschränkten Berechtigungen keine Kunden aus dem Raster „Kunden“ löschen kann.
1. **[ACP2E-4639](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4639.md)**: Es wird das Problem behoben, bei dem der Elementtyp der Anforderungsliste im GraphQL-Schema falsch geschrieben wurde. Das Feld „Älter“ `items` und der Typ `RequistionListItems` bleiben verfügbar, werden aber nicht mehr unterstützt.
1. **[AC-16530](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-16530.md)**: Es wurde ein Problem behoben, bei dem der Warenkorb geplante Aktualisierungen der Katalogpreisregeln nicht einheitlich widerspiegelte.
1. **[ACP2E-4977](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4977.md)**: Behebt das Problem, dass die Gesamtsummen der Rechnungen und Gutschriften für konfigurierbare Produkte keine feste Produktsteuer (Fixed Product Tax, FPT) enthalten, was zu Gesamtsummen führt, die niedriger als die Bestellsumme sind.
1. **[AC-12854](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-12854.md)**: Es wird ein Problem behoben, bei dem durch die Neuanordnung einer Bestellung im Administrator eine neue Bestellnummer mit einem Suffix `-1` erstellt wird, anstatt die nächste sequenzielle Bestellnummer zuzuweisen.
1. **[AC-11389](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-11389.md)**: Es wurde ein Problem behoben, bei dem Rabatte, Steuern und Auftragssummen in einigen Rundungsszenarien falsch berechnet wurden.
1. **[ACP2E-5015](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5015.md)**: Es wurde ein Problem behoben, durch das das Speichern eines freigegebenen Katalogs in der Admin-Liste unbeabsichtigt zugewiesene Produkte und Preise entfernen kann, wenn erforderliche Katalogdaten nicht verfügbar sind.
1. **[ACP2E-4998](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4998.md)**: Es wurde ein Problem behoben, bei dem die `POST /V1/products/tier-prices`-REST-API-Anfrage für die gesamte Anfrage fehlgeschlagen ist, wenn keine SKU in der Payload vorhanden war, was verhinderte, dass gültige SKUs aktualisiert wurden.
1. **[AC-14940](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-14940.md)**: Es wurde ein Problem behoben, bei dem durch Klicken auf [!UICONTROL Reset Password] für ein Kundenkonto im Admin-Bereich in einigen Fällen im Zusammenhang mit dem Store die E-Mail zum Zurücksetzen des Kennworts nicht gesendet wurde.
1. **[ACP2E-5101](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5101.md)**: Es wurde ein Problem behoben, bei dem die Installation des B2B-Moduls fehlgeschlagen ist, wenn Indexer auf **[!UICONTROL Update on Schedule]** gesetzt waren.
1. **[ACP2E-5205](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5205.md)**: Behebt das Problem, wenn das Laden von Kategorien viel Zeit in Anspruch nimmt oder eine Zeitüberschreitung verursacht, wenn eine große Anzahl von Kategorien und Produkten betroffen ist. Außerdem wird die Produktanzahl für jedes Kategorieblatt korrekt angezeigt.
1. **[ACP2E-3211](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-3211.md)**: Es wird ein Problem behoben, bei dem beim gleichzeitigen Hinzufügen desselben Produkts zum Warenkorb in der Storefront separate Artikel im Warenkorb für dieselbe SKU erstellt werden, anstatt sie in einem einzigen Artikel zu kombinieren.
1. **[ACP2E-5223](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5223.md)**: Es wird das Problem behoben, dass der **[!UICONTROL Catalog Permissions]**-Index Websites enthält, die aus einer Kundengruppe ausgeschlossen sind.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
