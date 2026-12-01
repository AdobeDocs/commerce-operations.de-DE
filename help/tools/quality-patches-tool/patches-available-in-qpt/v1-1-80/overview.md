---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.80'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.80 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-wordcount: '413'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.80

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.80 verfügbaren Patches behoben wurden.

QPT v1.1.80 enthält die folgenden Patches:

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)**: Es wurde ein Problem behoben, bei dem im Raster „Kundenauftragsarchiv“ ein falscher Bestellstatus angezeigt wurde, wenn die asynchrone Indizierung aktiviert war.
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)**: Es wird das Problem behoben, dass Admin-Rasterfilter unter Verwendung von Datumsattributen keine Ergebnisse zurückgeben, da die Zeitzone zwischen dem ausgewählten Datum, den gespeicherten [!DNL UTC]-Werten und der konfigurierten Speicherzeitzone nicht übereinstimmt.
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)**: Es wurde das Problem behoben, dass die Verkaufsfähigkeit von Bundle-Produkten nach der Stornierung der Bestellung falsch neu berechnet wurde.
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)**: Es wurde das Problem behoben, dass während des Flusses **[!UICONTROL Login as Customer]** ein Nullanführungseintrag in der Datenbanktabelle `quote` erstellt wurde.
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)**: Es wurde ein Problem behoben, bei dem das Speichern oder Bearbeiten von Produkten in Admin für Produkte mit großen Attributsätzen langsam ist.
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)**: Behebt das Problem, dass der `sales_clean_quotes` Cron-Auftrag Leistungsprobleme aufweist.
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)**: Behebt das Problem, dass der Unternehmensstatus in der GraphQL-Antwort nicht zurückgegeben wird.
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)**: Behebt das Problem, dass der Analytics-Cron-Auftrag während der Ausführung zu Leistungseinbußen führt, was die Gesamtsystemleistung verbessert.
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)**: Behebt das Problem, dass Platzhalterbilder nicht in die Storefront geladen werden, wenn ein Store-Code in der URL enthalten ist.
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)**: Es wurde ein Problem behoben, bei dem die Rückerstattung von Online-Bestellungen mit einem PayPal-Fehler fehlschlug, der besagt, dass das *PayPal-Gateway die Anfrage ablehnt. Interner Fehler.*.
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)**: Es wurde das Problem behoben, dass einige Storefront-JavaScript-Dateien zweimal angefordert und ausgeführt wurden, was zu zeitweiligen doppelten Ladevorgängen und instabilem Verhalten führte.
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)**: Es wurde ein Problem behoben, bei dem USPS-Versandmethoden an der Kasse nicht verfügbar sind und Versandschätzungen für bestimmte Produkte falsch sind, einschließlich Bestellungen, die in mehrere Pakete aufgeteilt sind.
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)**: Es wird das Problem behoben, dass der Attributbereich der Warenkorbpreisregel für **[!UICONTROL Category (Parent Only)]** und **[!UICONTROL Category (Children Only)]** beim Abrufen oder Aktualisieren von Regeln über die [!DNL REST]-API nicht offen gelegt wird.
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)**: Es wird das Problem behoben, dass das Attribut „Gewichtung“ auf der Produktseite der Storefront nur einen unformatierten numerischen Wert im Abschnitt **[!UICONTROL Additional Information]** oder **[!UICONTROL More Information]** ohne die konfigurierte Maßeinheit (lbs oder kgs) anzeigt.
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)**: Es wurde ein Problem behoben, bei dem die Validierung von Versandadressen in der [!DNL REST]-API nicht der in Admin definierten Attributkonfiguration entspricht.
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)**: Es wurde das Problem behoben, dass **[!UICONTROL Add to Cart]** in der Storefront in iOS [!DNL Safari] gelegentlich aufgrund rekursiver Aufrufe des New Relic-Überwachungsskripts fehlschlägt, was zu Seitenneuladungen führt.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
