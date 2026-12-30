---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.87 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.87

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.87 verfügbaren Patches behoben wurden.

QPT v1.1.87 enthält die folgenden Patches:

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**: Es wurde das Problem behoben, dass veraltete [!DNL Redis]-, [!DNL Valkey]-, Datei- und L1/L2-Cache-Konfigurationen nach dem Upgrade auf Adobe Commerce 2.4.9 nicht mehr funktionieren.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**: Es wird das Problem behoben, dass beim Exportieren großer Datensätze für erweiterte Berichte fehlschlägt.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**: Es wird das Problem behoben, dass der [!DNL Customer Grid]-Indexer während der Bereitstellung ungültig gemacht wird, selbst wenn seine Konfiguration nicht geändert wurde, was eine unnötige vollständige Neuindizierung auslöst.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**: Es wurde ein Problem behoben, durch das beim Speichern eines Produkts für eine bestimmte Store-Ansicht als Admin-Benutzerin oder -Benutzer mit eingeschränkten Berechtigungen das Produkt deaktiviert werden kann, obwohl sein Status im Bereich **[!UICONTROL Global]** konfiguriert ist und nicht geändert wurde.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: Es wurde ein Problem behoben, bei dem das Hinzufügen eines Produkts zum Warenkorb für Kunden, die freigegebene Kataloge verwenden, langsam ist, insbesondere in Geschäften mit großen Produktkatalogen oder vielen freigegebenen Katalogzuweisungen.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**: Es wird das Problem behoben, dass gleichzeitige Aktualisierungen von Abonnements für dieselbe Datenbanktabelle mit einem Datenbank-Deadlock fehlschlagen können oder dass ein *Trigger bereits vorhanden ist*.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: Es wurde das Problem behoben, dass beim Erstellen oder Bearbeiten eines Steuersatzes ein PHP 8.5-Veraltungsfehler auftrat.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: Es wird das Problem behoben, dass bei einer partiellen Kundenkonto-Aktualisierung über die API Kundenattribute mit Standardwerten zurückgesetzt werden, auch wenn diese Attribute nicht in der Anfrage enthalten sind.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: Es wird das Problem behoben, bei dem die `updateCustomerV2` GraphQL-Mutation länger dauert, bis sie auf eine steigende Anzahl gespeicherter Adressen eines Kunden reagiert, selbst wenn bei der Aktualisierung nur ein Kontofeld geändert wird.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: Behebt das Problem, dass Gastbesucher, die mit einem Kundensegment übereinstimmen, eine unnötige **[!UICONTROL Full Page Cache]**-Fragmentierung verursachen.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: Es wurde ein Problem behoben, bei dem die Vorschau einer E-Mail-Vorlage mit Variablen einen Fehler generiert.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: Behebt Probleme mit der Kategorie-URL-Verwaltung, einschließlich veralteter Store-View-URL-Pfade nach URL-Schlüsseländerungen, falscher URL-Pfadaktualisierungen beim Zurücksetzen von URL-Schlüsseln auf **[!UICONTROL Use Default Value]**, Fehlern beim Verschieben von Kategorien in Stores mit einer großen Anzahl von URL-Umschreibungen und fehlenden URL-Pfadneuberechnungen für verschobene Kategorien und deren Unterkategorien.
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**: Es wird ein Problem behoben, bei dem das Zurücksetzen von **[!UICONTROL URL Key]** einer übergeordneten Kategorie auf den Standardwert für eine Store-Ansicht dazu führt, dass URL-Pfade von Unterkategorien überschrieben werden, selbst wenn sie mit den Werten übereinstimmen, die für alle Store-Ansichten verwendet werden, es sei denn, eine Unterkategorie verfügt über eine eigene URL-Schlüssel-Überschreibung.
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**: Es wurde ein Problem behoben, durch das beim Speichern der Kontoinformationen eines Kunden, der keinem Unternehmen zugewiesen ist, unerwartet die aktiven Zugriffstoken des Kunden auf einer B2B-Website widerrufen wurden.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: Es wurde das Problem behoben, dass GraphQL-Produktpreise ohne Steuer zurückgegeben wurden, wenn **[!UICONTROL Display Product Prices in Catalog]** und **[!UICONTROL Display Shipping Amount]** beide auf **[!UICONTROL Including Tax]** gesetzt waren.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**: Es wird das Problem behoben, dass die Aktualisierung eines freigegebenen Katalogs zu einem Sperrwartetimeout führen kann, während Kategorieberechtigungen gleichzeitig verarbeitet werden.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: Es wurde das Problem behoben, dass Kundinnen und Kunden das Auschecken für Produkte nicht abschließen können, wenn **[!UICONTROL Manage Stock]** während der gleichzeitigen Auftragsverarbeitung deaktiviert ist.
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**: Es wurde ein Problem behoben, bei dem beim Checkout die ursprüngliche Versandrate anstelle des ausgehandelten Versandbetrags von 0,00 $ im **[!UICONTROL Order Summary]** für ein verhandelbares Angebot angezeigt wurde.
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**: Es wurde ein Problem behoben, bei dem GraphQL-Anfragen zum Festlegen von Abrechnungs- oder Versandadressen für einen Warenkorb abgelehnt wurden, wenn die Telefonnummer weggelassen wurde, selbst wenn **[!UICONTROL Show Telephone]** auf *Optional* gesetzt war.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: Es wird das Problem behoben, dass beim Wechsel eines Indexers von **[!UICONTROL Update on Save]** zu **[!UICONTROL Update by Schedule]** der Fehler auftritt, dass eine erforderliche Änderungsprotokolltabelle fehlt.
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**: Es wird das Problem behoben, dass die `updateCustomerV2`-GraphQL-Mutation keine benutzerdefinierten Kundenattributwerte für Kunden auf nicht standardmäßigen Websites speichert, wenn die Kopfzeile `X-Adobe-Company` in der Anfrage enthalten ist.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**: Behebt das Problem, dass GraphQL-Warenkorbvorgänge in Geschäften, die viele Kundensegmente und Warenkorbpreisregelrabatte basierend auf Kundensegmenten haben, langsam reagieren und nicht aktualisiert werden, wenn qualifizierte Produkte zum Warenkorb hinzugefügt oder daraus entfernt werden.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: Behebt das Problem, dass abgelaufene persistente Anführungszeichen nicht gelöscht werden, wenn der `persistent_clear_expired` Cron-Auftrag ausgeführt wird.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: Es wird das Problem behoben, dass eine Katalogpreisregel den Preis eines Produkts auf null reduziert, wenn ein Produktattribut für eine Store-Ansicht explizit leer ist.
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**: Es wird das Problem behoben, dass konfigurierbare Produktvarianten nicht alle übereinstimmenden Katalogpreisregel-Rabatte erhalten, wenn die Regeln gleiche Prioritäten haben.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**: Behebt das Problem, dass einige Inventarreservierungen nicht gelöscht werden, wenn bei der Auftragserteilung ein Fehler auftritt.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**: Es wurde das Problem behoben, bei dem Produkte, die nicht der aktuellen Website zugewiesen sind, weiterhin zum Warenkorb hinzugefügt und gekauft werden können.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
