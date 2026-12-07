---
title: Quality Patches Tool v1.1.0-1.1.x - Versionshinweise
description: Erfahren Sie mehr über die für Adobe Commerce verfügbaren Patches und die von ihnen gelösten Probleme.
exl-id: 22262555-f5ea-49ad-98ad-ea8428ef66d5
type: Troubleshooting
autotag-review: '2026-05-29T17:40:45.034Z'
TQID: 'https://experienceleague.adobe.com/HHiR-UPHRK-dZCKE9L6H1bfm4hykrOgYsBm-XJv8zyE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a570c80f48f0c86f67ab87c40a08538cf0773f20
workflow-type: tm+mt
source-wordcount: '30084'
ht-degree: 0%
---
# Quality Patches Tool v1.1.0-1.1.x - Versionshinweise

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) stellt individuelle Patches bereit, die von Adobe und der Magento Open Source-Community entwickelt wurden. Damit können Sie allgemeine Informationen zu allen einzelnen Patches, die für die installierte Version von Adobe Commerce verfügbar sind, anwenden, zurücksetzen und anzeigen. Sie können Patches auf Adobe Commerce- und Magento Open Source-Projekte anwenden, unabhängig davon, wer den Patch entwickelt hat. Sie können beispielsweise einen von der Community entwickelten Patch auf Adobe Commerce-Projekte anwenden.

>[!INFO]
>
>Anweisungen zum Anwenden von Patches für Ihre Adobe Commerce-Projekte finden Sie unter [Patches anwenden](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=de#apply-individual-patches). Siehe [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Software-Update-Handbuch, um eine vollständige Liste der veröffentlichten Patches zu erhalten.

>[!INFO]
>
>Informationen zu [!DNL quality patches], das von der Community für Magento Open Source erstellt wurde, finden Sie in den [Versionshinweisen](https://github.com/magento/quality-patches/blob/master/community-release-notes.md).

## v1.1.87 {#v1-1-87}

* **AC-17867** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wurde das Problem behoben, dass veraltete Redis-, Valkey-, Datei- und L1/L2-Cache-Konfigurationen nach dem Upgrade auf Adobe Commerce 2.4.9 nicht mehr funktionieren.
* **ACP2E-5167** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wird das Problem behoben, dass der Kundenraster-Indexer während der Bereitstellung ungültig gemacht wird, selbst wenn seine Konfiguration nicht geändert wurde, was eine unnötige vollständige Neuindizierung auslöst.
* **ACP2E-5252** (für Adobe Commerce >=2.4.4 &lt;2.4.10) - Es wird das Problem behoben, dass beim Speichern eines Produkts für eine bestimmte Store-Ansicht als Admin-Benutzerin oder -Benutzer mit eingeschränkten Berechtigungen das Produkt deaktiviert werden kann, obwohl sein Status im globalen Umfang konfiguriert ist und nicht geändert wurde.
* **ACP2E-5257** (für Adobe Commerce, B2B >=1.3.3 &lt;1.5.4) - Es wurde das Problem behoben, dass das Hinzufügen eines Produkts zum Warenkorb für Kunden, die freigegebene Kataloge verwenden, langsam ist, insbesondere in Geschäften mit großen Produktkatalogen oder vielen freigegebenen Katalogzuweisungen.
* **ACP2E-5278** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.10) - Fehlerkorrektur - Der Export großer Datensätze für erweiterte Berichte schlägt fehl.
* **ACP2E-5305** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wurde das Problem behoben, dass beim Erstellen oder Bearbeiten eines Steuersatzes ein PHP 8.5-Verwerfungsfehler auftrat.
* **ACP2E-5320** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wurde das Problem behoben, dass bei einer partiellen Kundenkonto-Aktualisierung über die API Kundenattribute mit Standardwerten zurückgesetzt wurden, auch wenn diese Attribute nicht in der Anfrage enthalten sind.
* **ACP2E-5346** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wird das Problem behoben, bei dem die UpdateCustomerV2-GraphQL-Mutation länger dauert, bis sie reagiert, wenn die Anzahl der gespeicherten Adressen eines Kunden zunimmt, selbst wenn durch die Aktualisierung nur ein Kontofeld geändert wird.
* **ACP2E-5367** (für Adobe Commerce >=2.4.9 &lt;2.4.10) - Es wurde ein Problem behoben, bei dem Gastbesucher, die mit einem Kundensegment übereinstimmten, eine unnötige Fragmentierung des vollständigen Seiten-Caches verursachten.
* **ACP2E-5375** (für Adobe Commerce >=2.4.7 &lt;2.4.10) - Es wird das Problem behoben, dass gleichzeitige Aktualisierungen von Abonnements für dieselbe Datenbanktabelle mit einem Datenbank-Deadlock oder dem Fehler &quot;Trigger existiert bereits“ fehlschlagen können.
* **ACP2E-5379** (für Adobe Commerce und Magento Open Source >=2.4.5-p17 &lt;2.4.6 || >=2.4.6-p15 &lt;2.4.7 || >=2.4.7-p10 &lt;2.4.8 || >=2.4.8-p5 &lt;2.4.10) - Behebt das Problem, dass die Vorschau einer E-Mail-Vorlage mit Variablen einen Fehler erzeugt.
* **ACP2E-5390** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt Probleme bei der Verwaltung von Kategorie-URLs, einschließlich veralteter Store-View-URL-Pfade nach URL-Schlüsseländerungen, falscher URL-Pfadaktualisierungen beim Zurücksetzen von URL-Schlüsseln auf den Standardwert, Fehlern beim Verschieben von Kategorien in Geschäften mit einer großen Anzahl von URL-Neuschreibungen und fehlenden URL-Pfadneuberechnungen für verschobene Kategorien und deren Unterkategorien.
* **ACP2E-5326** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.10) - Es wird das Problem behoben, bei dem durch Zurücksetzen des URL-Schlüssels einer übergeordneten Kategorie auf den Standardwert für eine Store-Ansicht Unterkategorie-URL-Pfade überschrieben werden, selbst wenn sie mit den Werten übereinstimmen, die für alle Store-Ansichten verwendet werden, es sei denn, eine Unterkategorie verfügt über eine eigene URL-Schlüssel-Überschreibung.
* **ACP2E-5411** (für Adobe Commerce, B2B >=1.5.2 &lt;1.5.4) - Es wurde das Problem behoben, dass die aktiven Zugriffstoken eines Unternehmensbenutzers unerwartet widerrufen werden, wenn er seine Kontoinformationen speichert.
* **ACP2E-5441** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass GraphQL-Produktpreise ohne Steuer zurückgegeben wurden, wenn „Produktpreise im Katalog anzeigen“ und „Versandbetrag anzeigen“ beide auf „Steuer einschließen“ gesetzt waren.
* **ACP2E-5457** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wurde das Problem behoben, dass Kunden den Checkout für Produkte nicht abschließen können, wenn „Lager verwalten“ während der gleichzeitigen Auftragsverarbeitung deaktiviert ist.
* **ACP2E-5477** (für Adobe Commerce, B2B >=1.3.3 &lt;1.5.4) - Es wurde das Problem behoben, dass die Aktualisierung eines freigegebenen Katalogs zu einem Sperrwartetimeout führen kann, während Kategorieberechtigungen gleichzeitig verarbeitet werden.
* **ACP2E-5496** (für Adobe Commerce, B2B >=1.3.3 &lt;1.5.4) - Es wurde das Problem behoben, bei dem an der Kasse die ursprüngliche Versandrate anstelle des ausgehandelten Versandbetrags von 0,00 USD in der Bestellzusammenfassung für ein verhandelbares Angebot angezeigt wurde.
* **ACP2E-5498** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wird das Problem behoben, dass GraphQL-Anfragen zum Festlegen von Rechnungs- oder Versandadressen für einen Warenkorb abgelehnt werden, wenn die Telefonnummer weggelassen wird, auch wenn „Telefonnummer anzeigen“ auf „Optional“ gesetzt ist.
* **ACP2E-5510** (für Adobe Commerce >=2.4.8 &lt;2.4.10) - Es wird das Problem behoben, dass das Wechseln eines Indexers von „Aktualisieren“ zu „Aktualisieren nach Zeitplan“ fehlschlägt, mit dem Fehler, dass eine erforderliche Änderungsprotokolltabelle fehlt.
* **ACP2E-5522** (für Adobe Commerce, B2B 1.5.3) - Es wurde das Problem behoben, dass die GraphQL-Mutation updateCustomerV2 keine benutzerdefinierten Attributwerte für Kunden auf nicht standardmäßigen Websites speichert, wenn die Kopfzeile X-Adobe-Company in der Anfrage enthalten ist.
* **ACP2E-5532** (für Adobe Commerce >=2.4.9 &lt;2.4.10) - Behebt das Problem, dass GraphQL-Warenkorboperationen in Geschäften, die viele Kundensegmente und Warenkorbpreisregelrabatte basierend auf Kundensegmenten haben, langsam reagieren und nicht aktualisiert werden, wenn qualifizierte Produkte zum Warenkorb hinzugefügt oder daraus entfernt werden.
* **ACP2E-3493** (für Adobe Commerce und Magento Open Source >=2.4.5-p17 &lt;2.4.6 || >=2.4.6-p15 &lt;2.4.7 || >=2.4.7-p10 &lt;2.4.8 || >=2.4.8-p5 &lt;2.4.9) - Behebt das Problem, dass abgelaufene persistente Anführungszeichen nicht gelöscht werden, wenn der Cron-Auftrag persistent_clear_expi ausgeführt wird.
* **ACP2E-5547** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wird das Problem behoben, dass eine Katalogpreisregel den Preis eines Produkts auf null reduziert, wenn ein Produktattribut für eine Store-Ansicht explizit leer ist.
* **ACP2E-5550** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass konfigurierbare Produktvarianten nicht alle passenden Preisnachlässe für Katalogregeln erhalten, wenn die Regeln gleiche Prioritäten haben.
* **ACP2E-5240** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wurde das Problem behoben, dass einige Inventarreservierungen nicht gelöscht wurden, wenn bei der Auftragserteilung ein Fehler auftritt.
* **AC-15054** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem Produkte, die der aktuellen Website nicht zugewiesen sind, weiterhin zum Warenkorb hinzugefügt und gekauft werden können.
* Aktualisierte Versionen: **ACSD-61845**, **ACP2E-5354**
* Ersetzte Patches: **ACSD-63406**, **ACSD-66120**, **ACP2E-4695**, **ACP2E-5185**

## v1.1.86 {#v1-1-86}

* **ACP2E-3094** (für Adobe Commerce >=2.4.5 &lt;2.4.8) - Es wurde das Problem behoben, dass das Anzeigen oder Bearbeiten von [!UICONTROL Category Permissions] für eine Kategorie mit vielen Berechtigungen dazu führen kann, dass der Browser nicht mehr reagiert.
* **ACP2E-5046** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass beim Aktualisieren der Seite beim Erstellen einer Bestellung im Admin dieselbe SKU mehrmals hinzugefügt wurde.
* **ACP2E-5050** (für Adobe Commerce >=2.4.6 &lt;2.4.10) - Es wurde das Problem behoben, dass beim Anzeigen oder Speichern einer RMA in der Admin im Bericht [!UICONTROL Action Logs] die RMA-Nummer nicht angezeigt wurde.
* **ACP2E-5057** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass GraphQL-Abfragen für Bundle-Produkte globale Bundle-Optionspreise anstelle website-spezifischer Preise zurückgeben, wenn [!UICONTROL Catalog Price Scope] auf *Website* gesetzt war.
* **ACP2E-5061** (für Adobe Commerce >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass eine Merchandising-Regel für Kategorien `AND` Bedingungen nicht mit einer Bedingung kombinieren kann, die einem von mehreren Werten entspricht.
* **ACP2E-5071** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.10) - Es wird das Problem behoben, dass die Nachricht Nicht verfügbar auf Lager nicht immer auf der Produktseite angezeigt wird, wenn der Warenkorb des Käufers bereits die volle verfügbare Menge enthält.
* **ACP2E-5094** (für Adobe Commerce und Magento Open Source >=2.4.6-p3 &lt;2.4.7 || >=2.4.8 &lt;2.4.10) - Behebt das Problem, dass das Laden von Seiten deutlich langsamer ist, wenn eine `MAGENTO_DC_*` Umgebungsvariable festgelegt ist.
* **ACP2E-5118** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass die Page Builder-Vorschau nicht gerendert wird, wenn der [!UICONTROL Translations]-Cache deaktiviert ist.
* **ACP2E-5134** (für Adobe Commerce >=2.4.6 &lt;2.4.10) - Es wird ein Problem behoben, bei dem das Entfernen eines in einem Bundle enthaltenen Produkts aus der [!UICONTROL Shared Catalog] des Unternehmens das Bundle-Produkt im Warenkorb belässt und einen Fehler im Warenkorb und während des Checkouts verursacht.
* **ACP2E-5146** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.4) - Es wurde das Problem behoben, dass ein Admin-Benutzer, der auf bestimmte Websites beschränkt ist, keine Kunden löschen kann, wenn ein Kunde auf einer anderen Website dieselbe ID wie der Admin-Benutzer hat.
* **ACP2E-5176** (für Adobe Commerce >=2.4.7 &lt;2.4.10) - Es wurde das Problem behoben, dass E-Commerce-Ereignisse, die an [!DNL Google Analytics] 4 bis [!DNL Google Tag Manager] gesendet wurden, das Format [!DNL Universal Analytics] verwendeten und mehrere Checkout-Ereignisse ausließen.
* **ACP2E-5185** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde ein Problem behoben, bei dem beim Verschieben einer Kategorie in der Kategoriestruktur der Fehler angezeigt wurde, *Beim Verschieben einer Kategorie ist ein Fehler aufgetreten*, oder der Vorgang dauert mehrere Minuten, wenn der Speicher viele URL-Neuschreibungen aufweist.
* **ACP2E-4191** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass bestimmte REST-API-Anfragen in eine Endlosschleife geraten, wenn der Cache für EAV-Typen und -Attribute deaktiviert ist.
* **ACP2E-4973** (für Adobe Commerce und Magento Open Source >=2.4.8-p1 &lt;2.4.9) - Es wird das Problem behoben, dass beim Wechsel von [!UICONTROL In-Store Delivery] zu einer anderen Versandmethode die zugehörige Speicheradresse nicht aus dem Warenkorb gelöscht wird.
* **ACP2E-5221** (für Adobe Commerce, B2B >=1.5.3 &lt;1.5.4) - Es wurde das Problem behoben, dass der [!UICONTROL Catalog Product Permissions] Indexer erheblich länger dauert, wenn [!UICONTROL Quick Order] in Installationen mit vielen Stores und Kundengruppen aktiviert ist.
* **ACP2E-5245** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass ein neu registrierter Kunde, der dieselbe Adresse für Versand und Rechnungsstellung bei seiner ersten Bestellung verwendet, diese Adresse während seines nächsten Checkouts zweimal aufgeführt sieht.
* **ACP2E-5248** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass Admin-Benutzer ohne [!UICONTROL Edit Product Status]-Berechtigung beim Öffnen der Seite [!UICONTROL Add Product] in PHP 8.5 den Fehler *Null als Array-Offset* als veraltet ansehen mussten.
* **ACP2E-5254** (für Adobe Commerce, B2B >=1.5.2 &lt;1.5.4) - Es wird das Problem behoben, dass Produkte, die zu einer Anforderungsliste hinzugefügt wurden, nicht angezeigt werden, wenn ein Kunde die Liste öffnet, bis der Cache gelöscht wurde.
* **ACP2E-5268** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Fehlerkorrektur - Das Erstellen eines konfigurierbaren Produkts schlägt fehl, wenn [!UICONTROL Enable Frontend Resize] auf *Nein* gesetzt ist.
* **ACP2E-3752** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass bei der Verarbeitung von Produktimporten der Fehler *Undefinierter Array-Schlüssel „apply_to“* ausgegeben wurde, wenn viele Produktimportvorgänge erstellt wurden.
* **ACP2E-5280** (für Adobe Commerce >=2.4.9 &lt;2.4.10) - Es wurde das Problem behoben, dass Kunden beim Anmelden einen Fehler finden, während [!UICONTROL Category Permissions] aktiviert ist.
* **ACP2E-5295** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Fehlerkorrektur: Die parallele Neuindizierung des Produktpreises schlägt mit dem Fehler *Fehler im untergeordneten Prozess fehl*, wenn er im selben Prozess nach dem Indexer [!UICONTROL Inventory] ausgeführt wird.
* **ACP2E-5298** (für Adobe Commerce >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass Admin-Benutzer mit Lesezugriff auf Warenkorbpreisregeln Gutscheincodes generieren oder löschen können.
* **ACP2E-5333** (für Adobe Commerce >=2.4.5 &lt;2.4.10) - Es wird das Problem behoben, dass das Aktualisieren eines Kundensegments mit einer [!UICONTROL Total Number of Orders]-Bedingung, die den `is not`-Operator verwendet und einen Wert von mindestens einem verwendet, mit dem folgenden Fehler fehlschlägt: *Unbekannter Operator angegeben.*.
* **ACP2E-5425** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Es wurde das Problem behoben, dass Kunden doppelte E-Mails zur Bestellbestätigung für dieselbe Bestellung erhalten.
* Aktualisierte Versionen: **ACSD-63578**

## v1.1.85 {#v1-1-85}

* **ACP2E-4929** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wird das Problem behoben, dass Attributbeschriftungen auf der Seite [!UICONTROL Compare Products] Übersetzungen aus einer anderen Store-Ansicht anstelle der aktuellen Store-Ansicht anzeigen.
* **ACP2E-5075** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.10) - Behebt das Problem, dass eine Warenkorb-Preisregel mit einem festen Betrag und einer Kategoriebedingung fälschlicherweise einen Rabatt auf alle untergeordneten Elemente eines Dynamischer-Preis-Bundle-Produkts angewendet hat, wenn die Regel nur mit dem übergeordneten Bundle-Produkt übereinstimmt.
* **ACP2E-5077** (für Adobe Commerce und Magento Open Source >=2.4.7-p7 &lt;2.4.10) - Behebt das Problem, dass gleichzeitige `customerCart` GraphQL-Abfragen oder `POST /V1/carts/mine REST`-Anfragen doppelte aktive Warenkörbe für Kunden erstellen, die noch keinen aktiven Warenkorb haben.
* **ACP2E-5088** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.10) - Behebt das Problem, dass der beständige Warenkorb eines Kunden gelöscht wird, wenn seine Sitzung abläuft.
* **ACP2E-3991** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass die Client-IP-Adresse nicht korrekt bestimmt wird.
* **ACP2E-5092** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.4) - Behebt das Problem, dass auf der Seite [!UICONTROL Company Profile] und der Admin-[!UICONTROL Customer Edit]-Seite ein Fehler angezeigt wird, wenn eine Unternehmensadresse, die ohne Region gespeichert wurde, später eine Region zu ihrem Land hinzugefügt wird.
* **ACP2E-5124** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Behebt das Problem, dass die Schaltfläche [!UICONTROL Import] in den Validierungsergebnissen weiterhin verfügbar ist, nachdem die Validierung fehlschlägt, wenn [!UICONTROL Validation Strategy] auf *Bei Fehler beenden* gesetzt ist.
* **AC-17456** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wurde das Problem behoben, dass beim Bearbeiten des Bereichs *[!UICONTROL Global]* auf der Seite [!UICONTROL Design Configuration] im Admin-Bedienfeld ein *HTTP 500*-Fehler in PHP 8.4 und 8.5 zurückgegeben wurde.
* **ACP2E-5212** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.4) - Es wurde das Problem behoben, dass [!UICONTROL Quick Order] Nicht-CSV-Dateien akzeptiert, die mit einer `.csv`-Erweiterung umbenannt wurden.
* **ACP2E-5300** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wird das Problem behoben, dass Keywords nach mehreren durch Leerzeichen oder Kommas getrennten Ordnungsnummern im Admin-Bedienfeld [!UICONTROL Orders]-Raster keine übereinstimmenden Bestellungen zurückgeben.
* **ACP2E-5354** (für Adobe Commerce, B2B >=1.5.3 &lt;1.5.4) - Es wird das Problem behoben, bei dem eine Aktualisierung eines Kunden über die REST-API dazu führt, dass ein mit einem Unternehmenskonto verknüpfter Kunde mehrmals im Admin [!UICONTROL Customers]-Raster angezeigt wird.
* **ACP2E-5208** (für Adobe Commerce, B2B >=1.5.1 &lt;1.5.4) - Es wird das Problem behoben, dass der Abschnitt [!UICONTROL Requisition List] bei jeder Storefront-Seitennavigation neu geladen wird, selbst wenn keine Änderungen vorgenommen wurden.
* Aktualisierte Versionen: **ACP2E-4894**
* Ersetzte Patches: **ACP2E-4626**

## v1.1.84 {#v1-1-84}

* **ACP2E-4913** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass Versand- und Rechnungsvorgänge aufgrund eines Deadlocks fehlschlagen.
* **ACP2E-5005** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.4) - Es wird das Problem behoben, bei dem die Menge einer Bundle-Produktoption in einem verhandelbaren Angebot auf ihren vorherigen Wert zurückgesetzt wird, wenn das Bundle-Produkt in der Admin neu konfiguriert und die Menge bearbeitet wird.
* **ACP2E-5009** (für Adobe Commerce >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass bei der Datenmigration von Magento Open Source zu Adobe Commerce geplante Kategoriedesignänderungen und geplante Produktaktualisierungen mit Sonderpreisen nicht korrekt migriert wurden, wodurch einige geplante Aktualisierungen während der Migration fehlten oder übersprungen wurden, und die Migrationsleistung verbessert wurde.
* **ACP2E-5017** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.4) - Es wurde das Problem behoben, dass die Abfrage der Kundenrolle über GraphQL einen *internen Server-Fehler* zurückgibt, wenn der Kunde keinem Unternehmen zugewiesen ist.
* **ACP2E-5027** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wird das Problem behoben, dass Indexer in einer Schleife stecken bleiben und die Neuindizierung nicht abgeschlossen wird, wenn die Dateisperrung aktiviert ist.
* **ACP2E-5029** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.10) - Es wurde das Problem behoben, dass Änderungen an Katalogpreisregeln in [!DNL Live Search] erst nach einer manuellen Resynchronisierung angezeigt wurden.
* **ACP2E-5041** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Behebt das Problem, dass beim Speichern eines Produkts während eines geplanten Updates die Storefront nach dem Ende der Aktualisierung den regulären Preis anstelle des [!UICONTROL Special Price] anzeigt.
* **ACP2E-5059** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.10) - Es wurde das Problem behoben, dass Kunden doppelte E-Mails zur Bestellbestätigung für dieselbe Bestellung erhalten.
* **ACP2E-5122** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wurde das Problem behoben, dass behandelte Fehler aus GraphQL-Anfragen für den Warenkorb fälschlicherweise in Ausnahmeprotokollen als Anwendungsfehler aufgezeichnet wurden.
* **ACP2E-5143** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass durch die GraphQL-Routing-Abfrage vollständige CMS-Seiteninhalte gerendert werden, wenn nur Routing-Metadaten angefordert werden, wodurch Datenbankabfragen für CMS-Seiten, die Page Builder-Widgets enthalten, zunehmen.
* **ACP2E-5183** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Behebt das Problem, dass die Bereitstellung statischer Inhalte in PHP 8.5 beim Kompilieren einer `LESS`-Datei, die die `@magento_import`-Direktive verwendet, fehlschlägt.
* **ACP2E-5242** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Es wurde ein Problem behoben, bei dem beim Überprüfen der Produktverfügbarkeit beim Hinzufügen von Artikeln zum Warenkorb ein Fehler angezeigt wurde, der angibt, dass die Website nicht gefunden werden kann.
* **ACP2E-5263** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wird das Problem behoben, dass das Exportieren von Produkten in eine CSV-Datei stoppen kann, bevor alle Produkte einbezogen werden, was zu einer unvollständigen Datei führt.
* **ACP2E-5034** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Behebt das Problem, dass durch die verhandelbare Angebotsverwaltung die Gesamtsummen bei der Neuberechnung eines Angebots nach Auswahl einer Versandmethode fälschlicherweise auf *Null* zurückgesetzt werden, Aktualisierungen von Produktoptionsmengen, die durch die Aktion [!UICONTROL Configure] im Admin vorgenommen wurden, verworfen werden und keine korrekten Rabatte auf Artikelebene widerspiegeln, die auf dynamische Preispaketprodukte in Angebots-Zwischensummen angewendet werden.
* **ACP2E-4741** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Behebt das Problem, dass ein Produkt aus der Storefront verschwindet, nachdem ein mit ihm verknüpftes Produkt als [!UICONTROL Related Product], [!UICONTROL Up-Sell] oder Crosssell gespeichert wurde, während ein nicht standardmäßiger Bestand und eine nicht standardmäßige Quelle verwendet werden.
* **ACP2E-5079** (für Adobe Commerce >=2.4.4 &lt;2.4.10) - Es wird das Problem behoben, dass bei der Auswertung eines Kundensegments, das mehreren Websites zugewiesen wurde, übereinstimmende Kunden nur von der ersten Website zurückgegeben werden, wenn Kundenkonten global freigegeben werden.
* **ACP2E-5127** (für Adobe Commerce, B2B >=1.3.3 &lt;1.5.4) - Es wurde das Problem behoben, dass beim Bearbeiten eines Unternehmenskontos im Admin-Bedienfeld mit einem nicht standardmäßigen Gebietsschema sein [!UICONTROL Credit Limit] auf *0* zurückgesetzt wurde.
* **AC-15494** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wird das Problem behoben, bei dem die Produktabfrage Produktnamen mit Sonderzeichen mit HTML-Escape-Zeichen anstelle der Originalzeichen zurückgibt.
* Aktualisierte Versionen: **AC-18096**, **ACSD-60584**, **ACSD-65775**
* Ersetzte Patches: **ACP2E-4801**, **ACP2E-4194**
* Aktualisierte Patches: **ACP2E-4815**

## v1.1.83 {#v1-1-83}

* **AC-18128** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.8-p6) - Es wurde das Problem behoben, bei dem von GraphQL zurückgegebene Bestelldaten und Bestellkommentar-Zeitstempel falsche Kalenderdaten in nicht englischen Gebietsschemaeinstellungen anzeigen.
* **AC-18096** (für Adobe Commerce und Magento Open Source >2.4.8 &lt;=2.4.9-p1) - Es wird das Problem behoben, dass Datumsfelder von Sales GraphQL Datumsangaben in einem anderen Format als frühere Versionen zurückgeben, indem das Datumsformat von Schrägstrich (`/`) auf DASH-getrennt (`-`) zurückgesetzt wird.
* **AC-17975** (für Adobe Commerce und Magento Open Source >=2.4.9 &lt;2.4.10) - Behebt mehrere PHP 8.5-Kompatibilitätsprobleme, die Admin-Workflows, Checkout-Authentifizierung, CAPTCHA-Verarbeitung, Kategorieverwaltung, Konfigurationsseiten und Befehlszeilenvorgänge in bestimmten PHP-Umgebungen beeinträchtigen.
* **ACP2E-4639** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.3) - Es wurde das Problem behoben, bei dem der Elementtyp der Anforderungsliste im GraphQL-Schema falsch geschrieben wurde, während das Feld „Ältere Elemente“ und der Typ `RequistionListItems` weiterhin verfügbar sind, aber veraltet sind.
* **ACP2E-4838** (für Adobe Commerce >=2.4.4 &lt;2.4.10) - Es wurde das Problem behoben, dass ein Admin-Benutzer mit eingeschränkten Berechtigungen keine Kunden aus dem Raster „Kunden“ löschen kann.
* **ACP2E-4877** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.4) - Es wurde das Problem behoben, dass mit **[!UICONTROL Payment on Account]** aufgegebene Bestellungen im Status *Ausstehend* nicht in Admin bearbeitet werden konnten.
* **ACP2E-4908** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.10) - Es wurde das Problem behoben, dass große Kataloge zu übermäßiger Speichernutzung in Redis oder [!DNL Valkey] führten, da für jedes Produkt in jeder Shop-Ansicht separate Layout-Cache-Einträge erstellt wurden.
* **AC-12854** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass durch die Neuanordnung einer Bestellung im Administrator eine neue Bestellnummer mit einem *-1*-Suffix erstellt wurde, anstatt die nächste sequenzielle Bestellnummer zuzuweisen.
* **ACP2E-4977** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass die Gesamtsummen der Rechnungen und Gutschriften für konfigurierbare Produkte keine **[!UICONTROL Fixed Product Tax]** (FPT) enthalten, was zu Gesamtsummen führt, die niedriger sind als die Bestellsumme.
* **AC-16530** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass der Warenkorb geplante Aktualisierungen der Katalogpreisregeln nicht einheitlich widerspiegelte.
* **AC-11389** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.9) - Es wurde das Problem behoben, bei dem Rabatte, Steuern und Auftragssummen in einigen Rundungsszenarien falsch berechnet wurden.
* **ACP2E-4998** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die `POST /V1/products/tier-prices` REST-API-Anfrage für die gesamte Anfrage fehlgeschlagen ist, wenn eine SKU in der Payload nicht vorhanden war, was verhinderte, dass gültige SKUs aktualisiert wurden.
* **ACP2E-5015** (für Adobe Commerce, B2B >=1.3.4 &lt;1.5.4) - Es wurde das Problem behoben, dass beim Speichern eines freigegebenen Katalogs in der Admin unbeabsichtigt zugewiesene Produkte und Preise entfernt wurden, wenn die erforderlichen Katalogdaten nicht verfügbar sind.
* **AC-14940** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass durch Klicken auf **[!UICONTROL Reset Password]** für ein Kundenkonto im Administrator in einigen Fällen die E-Mail zum Zurücksetzen des Kennworts nicht gesendet wurde.
* **ACP2E-5101** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die Installation des B2B-Moduls fehlschlug, wenn die Indexer auf *[!UICONTROL Update on Schedule]* eingestellt waren.
* **ACP2E-5205** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, wenn das Laden von Kategorien viel Zeit in Anspruch nimmt oder ein Timeout verursacht, wenn eine große Anzahl von Kategorien und Produkten betroffen ist. Außerdem wird die Produktanzahl jetzt für jedes Kategorieblatt korrekt angezeigt.
* **ACP2E-3211** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass beim gleichzeitigen Hinzufügen desselben Produkts zum Warenkorb in der Storefront separate Artikel im Warenkorb für dieselbe SKU erstellt werden, anstatt sie in einem einzigen Artikel zu kombinieren.
* **ACP2E-5223** (für Adobe Commerce >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass der `Catalog Permissions`-Index Websites enthält, die aus einer Kundengruppe ausgeschlossen sind.
* Aktualisierte Versionen: **MDVA-42855-V2**, **ACSD-55100**, **ACSD-61845**, **ACP2E-4732**, **ACP2E-4156**
* Ersetzte Patches: **ACSD-67643**

## v1.1.82 {#v1-1-82}

* **ACP2E-4194** (für Adobe Commerce und Magento Open Source >=2.4.7-p10 &lt;2.4.8 || >=2.4.8-p5 &lt;2.4.9) - Behebt das Problem, dass GraphQL-Antworten bei ungültigen, nicht autorisierten oder falsch formatierten Anfragen falsche HTTP-Status-Codes zurückgeben.
* **ACP2E-4547** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Behebt das Problem, dass ein Admin-Benutzer „Produkte nach SKU hinzufügen“ in Admin nicht verwenden kann, um Produkte aus dem Standardkatalog einer Bestellung für ein Unternehmen hinzuzufügen, das einer Kundengruppe zugewiesen wurde, die nicht mit einem freigegebenen Katalog verknüpft ist.
* **ACP2E-4593** (für Adobe Commerce >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass die für Website-Einschränkungen angezeigte CMS-Seite auf sekundären Websites in Bereitstellungen mit mehreren Websites falsch sein kann.
* **ACP2E-4682** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wird das Problem behoben, dass beim Besuch einer Storefront-Seite, die den Zitatstatus `isActive` überprüft, bei jedem Laden der Seite leere Zitatdatensätze erstellt.
* **ACP2E-4695** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt das Problem, dass der Katalogregel-Indexer zu viel Arbeitsspeicher verbraucht und nicht abgeschlossen werden kann, was zu Instabilität und Fehlern wegen zu wenig Arbeitsspeicher führt.
* **ACP2E-4698** (für Adobe Commerce und Magento Open Source >=2.4.7-p9 &lt;2.4.8 || >=2.4.8-p4 &lt;2.4.9) - Es wurde das Problem behoben, dass bei erneuter Bearbeitung eines Bildes in Page Builder-Textinhalten eine absolute Medien-URL gespeichert werden konnte, anstatt eine portable Medienanweisung beizubehalten.
* **ACP2E-4748** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass der Ablauf von Belohnungspunkten in Geschäften mit einem großen Belohnungspunktverlauf langsam verarbeitet werden kann, was zu Verzögerungen bei ablaufenden Belohnungspunkten führt.
* **ACP2E-4797** (für Adobe Commerce >=2.4.8 &lt;2.4.9) - Es wird das Problem behoben, dass die Eingabe von 4-Byte-Unicode-Zeichen in den WYSIWYG-Editor oder Page Builder-Inhalt in der Admin fälschlicherweise blockiert wird, selbst wenn die Datenbank so konfiguriert ist, dass sie UTF8MB4 unterstützt.
* **ACP2E-4799** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Behebt das Problem, bei dem die Abfrage von `requisition_lists` GraphQL einen Wert „total_count“ zurückgibt, der nur die Anzahl der Elemente auf der aktuellen Seite anstelle der Gesamtzahl der Anforderungslisten widerspiegelt, die den Abfragekriterien entsprechen.
* **ACP2E-4805** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass Checkout-API-Anfragen für konfigurierbare Produkte mit vielen untergeordneten Produkten erheblich langsamer werden können, wenn das erste verkaufbare untergeordnete Produkt spät in der Liste angezeigt wird.
* **ACP2E-4840** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem der in der GraphQL-Abfrage „Produkte“ angeforderte Mengenwert null zurückgibt.
* **ACP2E-4870** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass E-Mail-Benachrichtigungen zu Produktansichten die E-Mail-Einstellungen der Store-Ansicht ignorieren.
* **ACP2E-4875** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Es wurde das Problem behoben, dass beim Anzeigen von Kundenkonten mit großen Adressbüchern im Admin unerwartet Admin-Benutzer abgemeldet werden können.
* **ACP2E-4894** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass neue Aufträge verzögert in den Auftragsverwaltungsrastern von Admin angezeigt werden, wenn die asynchrone Indizierung für Stores mit hohem Volumen aktiviert ist.
* **ACP2E-4981** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass Page Builder-Produktkarussells Produkte in einer falschen Kategorieposition anzeigen und konfigurierbare Produkte einschließen, wenn übereinstimmende untergeordnete Produkte einzeln sichtbar sind.
* Aktualisierte Versionen: **ACSD-45255**, **ACSD-50849**
* Ersetzte Patches: **ACSD-49970-V3**, **ACSD-50260-V2**, **ACSD-54966**, **ACSD-63325**, **ACSD-64212**, **ACSD-66865**, **ACSD-69237**
* Veraltete Patches: **ACP2E-4815**

## v1.1.81 {#v1-1-81}

* **ACP2E-4300** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Es wird das Problem behoben, dass beim Ändern einer Kundengruppe in der Admin keine Katalogberechtigungen für die Storefront aktualisiert werden, wodurch der Katalog und der Warenkorb veraltete Berechtigungen widerspiegeln.
* **ACP2E-4401** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wird das Problem behoben, dass die Vorschau des geplanten Updates des Links zur Startseite mit konfigurierbaren Produkten zur Wartungsseite umleitet, anstatt die Produktliste anzuzeigen.
* **ACP2E-4395** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass bei der Erstellung von Gift Card-API-Produkten kein Fehler angezeigt wurde, wenn keine Beträge für den globalen Umfang angegeben wurden.
* **ACP2E-4468** (für Adobe Commerce >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass Admin-Benutzende mit Berechtigungen für den Umfang von Websites den Bannerinhalt nicht bearbeiten konnten.
* **ACP2E-4630** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass lange Produktnamen mit benutzerdefinierten Optionen nach Seitenumbrüchen benachbarte Spalten oder Artikel in mehrseitigen Rechnungs-, Versand-, Gutschriften- und Rückgabe-PDFs überschneiden, sodass Zeileneinträge unlesbar sind.
* **ACP2E-4680** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Es wurde das Problem behoben, dass nicht verkaufbare oder gelöschte Produkte aus abgeschlossenen verhandelbaren Angeboten verschwanden.
* **ACP2E-4709** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass CMS-Seiten bei Verwendung von Page Builder nicht gespeichert werden können.
* **ACP2E-4786** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.10) - Behebt das Problem, dass beim Exportieren von Produkten Dateien nicht geschrieben werden können, wenn der AWS S3-Remote-Speicher konfiguriert ist, da der Speichertreiber eine falsche Pfadauflösung aufweist.
* **ACP2E-4801** (für Adobe Commerce, B2B >=1.4.2 &lt;1.5.3) - Es wird das Problem behoben, dass die Aktualisierung der Mengen der Bundle-Produktoptionen über die Schaltfläche Konfigurieren in einem verhandelbaren Angebot vom Administrator nicht angewendet wird und Änderungen verworfen werden.
* **ACP2E-4815** (für Adobe Commerce und Magento Open Source >=2.4.6-p15 &lt;2.4.7 || >=2.4.7-p1 &lt;2.4.9) - Behebt mehrere GraphQL-Probleme, die zu PHP-Ausnahmefehlern in Protokollen, korrekter Zuordnung von Bestellungen mit Kundenkonten, die nach der Bestellung über GraphQL erstellt wurden, und Ausrichtung von Antworten mit GraphQL über HTTP-Spezifikationen führten.
* Aktualisierte Versionen: **ACSD-64212**, **ACSD-64523**, **ACSD-67347**
* Ersetzte Patches: **ACSD-67941**, **ACSD-64212**, **ACSD-68925**

## v1.1.80 {#v1-1-80}

* **ACP2E-4239** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wird das Problem behoben, dass Admin-Rasterfilter, die Datumsattribute verwenden, aufgrund von Zeitzonenunterschieden zwischen dem ausgewählten Datum, gespeicherten UTC-Werten und der konfigurierten Speicherzeitzone falsche Ergebnisse zurückgeben.
* **ACP2E-4472** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass beim Fluss „Als Kunde anmelden“ ein Nullzitat erstellt wurde.
* **ACP2E-4481** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass die Verkaufsfähigkeit von Bundle-Produkten nach Stornierung einer Bestellung nicht korrekt neu berechnet wurde.
* **ACP2E-4488** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass das Speichern oder Bearbeiten von Produkten in Admin bei Produkten mit großen Attributsätzen langsam ist.
* **ACP2E-4493** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass im Auftragsarchivierungsraster einen falschen Auftragsstatus anzeigt, wenn die asynchrone Indizierung aktiviert ist.
* **ACP2E-4496** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass der Cron-Vorgang von Analytics während der Ausführung zu Leistungseinbußen führt, was die Gesamtsystemleistung verbessert.
* **ACP2E-4533** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt das Problem, dass Platzhalterbilder nicht in die Storefront geladen werden, wenn ein Store-Code in der URL enthalten ist.
* **ACP2E-4552** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Es wurde das Problem behoben, bei dem der Unternehmensstatus in der GraphQL-Antwort nicht zurückgegeben wurde.
* **ACP2E-4610** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass der Cron-Auftrag „sales_clean_quotes“ Leistungsprobleme aufweist.
* **ACP2E-4615** (für Adobe Commerce >=2.4.4-p13 &lt;2.4.4-p17 || >=2.4.4-p18 &lt;2.4.5 || >=2.4.5-p12 &lt;2.4.6 || >=2.4.6-p10 &lt;2.4.7 || >=2.4.7-p5 &lt;2.4.9) - Behebt das Problem, bei dem Online-Bestellungen fehlschlagen mit dem Fehler PayPal „PayPal-Gateway lehnt Anfrage ab. Interner Fehler.“
* **ACP2E-4626** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass einige Storefront-JavaScript-Dateien zweimal angefordert und ausgeführt werden, was zu zeitweiligen doppelten Ladevorgängen und instabilem Verhalten führt.
* **ACP2E-4653** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem der Attributbereich Warenkorbpreisregel-Bedingung für „Kategorie (nur übergeordnetes Element)“ und „Kategorie (nur untergeordnete Elemente)“ beim Abrufen oder Aktualisieren von Regeln über die REST-API nicht offen gelegt wurde.
* **ACP2E-4808** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.10) - Es wurde das Problem behoben, dass das Attribut „Weight“ auf der Produktseite für Storefronts nur einen numerischen Rohwert im Abschnitt „Zusätzliche Informationen“ oder „Weitere Informationen“ ohne die konfigurierte Maßeinheit (lbs oder kgs) anzeigt.
* **ACP2E-4156** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die Validierung von Versandadressen in der REST-API nicht der in Admin definierten Attributkonfiguration entspricht.
* **ACP2E-4813** (für Adobe Commerce und Magento Open Source >=2.4.6-p3 &lt;2.4.6-p15 || >=2.4.7 &lt;2.4.7-p10 || >=2.4.8 &lt;2.4.8-p5) - Behebt das Problem, dass USPS-Versandmethoden an der Kasse nicht verfügbar sind und Versandschätzungen für bestimmte Produkte, einschließlich Bestellungen, die in mehrere Pakete aufgeteilt sind, falsch sind.
* **ACSD-53502** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, bei dem „Zum Warenkorb hinzufügen“ aufgrund rekursiver Aufrufe des New Relic-Überwachungsskripts zeitweise in der Storefront in iOS Safari fehlschlägt, was zu Seitenneuladungen führt.
* Aktualisierte Versionen: **AC-15210**, **MDVA-12304**, **ACSD-46520**, **ACSD-48627**, **ACSD-49898**, **ACSD-51291**, **ACSD-51358**, **ACSD-50815**, **ACSD-54106**, **ACSD-53636**, **ACSD-55100**, **ACSD-58008**, **ACSD-61133**, **ACSD-63286**, **ACSD-67941**, **ACSD-64546**, **ACSD-64118**, **ACSD-65822**, **ACSD-57477**, **ACSD-58108**, **ACSD-41,** ACSD-66149 **,** ACSD-66404 **,** ACSD-67250 **,** ACSD-67686 68925 **,** ACP2E-4402 **,** ACP2E-4505 **,** ACP2E-4603 **,** ACP2E-4706 **&#x200B;**
* Ersetzte Patches: **AC-15210**, **ACSD-58108**

## v1.1.79 {#v1-1-79}

* **AC-10737** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7-p5) - Es wurde ein Problem behoben, bei dem der Befehl bin/magento setup:db:status den JSON-Datentyp nicht erkennt.
* **ACP2E-4402** (für Adobe Commerce >=2.4.5 &lt;2.4.6 || >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass als deaktiviert erstellte Produkte nach der Aktivierung nicht wieder zu den zugehörigen Target-Regelergebnissen hinzugefügt wurden.
* **ACP2E-4505** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass es möglich war, eine Kategorie mit veralteten Daten von einer doppelten Browser-Registerkarte zu speichern, wodurch eine zirkuläre Abhängigkeit erzeugt wurde.
* **ACP2E-4531** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass beim Ändern des URL-Schlüssels einer CMS-Seite die hierarchische URL der Seite nicht aktualisiert wurde.
* **ACP2E-4601** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die Verarbeitung von Zahlungstransaktionen unter bestimmten Bedingungen ineffizient sein konnte.
* **ACP2E-4603** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, dass durch die Ausführung der Produktneuindizierung für Katalogberechtigungen vorhandene Berechtigungsindexzeilen unverändert blieben, sodass aktualisierte Kategorieberechtigungen nicht zuverlässig in Produkten angezeigt wurden.
* **ACP2E-4706** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass Produkte, die nicht im Admin-Bereich aktiviert waren, vom Zielregelindizierer übersprungen wurden.
* **ACP2E-4720** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass der kostenlose Versand für Bundle-Produkte mit Regeln zum Warenkorbabschlag nicht ordnungsgemäß angewendet oder entfernt wurde.
* **ACP2E-4411** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass der falsche Preis für ein Bundle-Produkt auf der Warenkorbseite und im Mini-Warenkorb für Geschäfte mit mehreren Währungen angezeigt wird.
* **ACP2E-4475** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass auf der Produktlistenseite nicht vorrätige Produkte fälschlicherweise nach Preis gefiltert und sortiert werden, wenn die Option „Nicht vorrätige Produkte anzeigen“ aktiviert ist.
* **ACP2E-4110** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass bei Paketprodukten mit einem Sonderpreis falsche Beträge in PDP und PLP in einer nicht standardmäßigen Währung angezeigt wurden.
* **AC-10698** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Das Problem wurde behoben, dass das System die Währung auf der Ebene aller Bestellungen sendete, anstatt sie einzelnen Bestellungen zuzuordnen. Transaktionspreise und -summen werden jetzt pro Bestellung an Google Tag gesendet, wodurch die Tracking-Genauigkeit der E-Commerce-Daten verbessert wird.
* Aktualisierte Versionen: **ACSD-67383**, **ACSD-69203**
* Ersetzte Patches: **ACSD-67370**, **ACSD-69319**

## v1.1.78 {#v1-1-78}

* **ACP2E-4416** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass Kundenbelohnungspunkte nicht initialisiert wurden, wenn sie in der Admin erstellt wurden.
* **ACP2E-4419** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Behebt das Problem, dass Geschenkkarten nach erfolgreicher Validierung von reCAPTCHA v2 („Ich bin kein Roboter„) in der Storefront beim Checkout nicht korrekt angewendet werden.
* **ACP2E-4431** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wird das Problem behoben, dass verwandte Produkte, die von den Zielregeln abgeglichen werden, während des Neuindizierungsprozesses gelöscht werden.
* **ACP2E-4448** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wird das Problem behoben, dass Konfigurationsänderungen, die während Redis-Ausfällen vorgenommen wurden, nach der Wiederherstellung von Redis nicht widergespiegelt werden, was dazu führt, dass veraltete Werte bestehen bleiben.
* **ACP2E-4452** (für Adobe Commerce, B2B >=1.5.1 &lt;1.5.3) - Behebt das Problem, dass Produktpreise auf der Schnellbestellungsseite unabhängig von der Steueranzeigekonfiguration Steuern enthalten.
* **ACP2E-4456** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem durch Stornieren einer Bestellung mit einer GraphQL-Mutation eine Bestellung, die vollständig mit Geschenkgutscheinen bezahlt wurde, nicht in den Status „Geschlossen“ wechselt.
* **ACP2E-4507** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass bei Anfragen zum Zurücksetzen des Kundenkennworts, die durch GraphQL-Mutationen vorgenommen wurden, die Konfiguration der Kennwortoptionen nicht angewendet wurde.
* **ACP2E-4513** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass abgelaufene CAPTCHA-Bilder nicht aus dem System gelöscht wurden.
* **ACP2E-4522** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Es wird das Problem behoben, bei dem ein zeitweiliger Fehler mit doppelten Schlüsseln in der Tabelle quote_coupons auftritt, wenn mehrere Anfragen zum Zusammenführen des Warenkorbs oder zum Speichern von Angeboten gleichzeitig ausgeführt werden.
* **ACP2E-4528** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem der Stadtvalidierung in Kundenadressen, die jetzt einen Schrägstrich (/) zulässt und ungültige Zeichen wie !, &quot;, # und ? zurückweist.
* **ACP2E-4535** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem das Senden des Formulars mit vergessenem Kennwort dazu führte, dass die Sitzung zerstört oder neu generiert wurde (PHPSESSID-Änderungen) und der Gastkorb gelöscht wurde.
* **ACP2E-4540** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass die Fotorama-Bibliothek nicht korrekt geladen wurde, sodass nur das erste angehängte Bild angezeigt wurde.
* **ACP2E-4555** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass moderne Telefonnummern &quot;.“ enthalten. oder &quot;/&quot; werden nicht ordnungsgemäß validiert.
* **ACP2E-4565** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Behebt das Problem, dass die Abfrage von Company GraphQL „Der aktuelle Kunde ist nicht autorisiert“ zurückgibt, wenn der Header X-Adobe-Company verwendet wird.
* **ACP2E-4591** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem Kundensegmente, die auf der Bestellanzahl basieren, wie z. B. „Erstkäufer“, nicht aktualisiert wurden, wenn Bestellungen über die REST-API aufgegeben wurden.
* **ACP2E-4609** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.9) - Es wurde das Problem behoben, dass auf der Seite Meine Anführungszeichen keine Anführungszeichen angezeigt wurden, wenn einige Anführungszeichen gelöschte Produkte enthalten.
* **ACP2E-4613** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.9) - Behebt das Problem, dass große Medienverzeichnisstrukturen zu langsamen getTree-Antworten führten, was zu verlängerten Ladezeiten der Media Gallery-Verzeichnisstruktur führte.
* **ACP2E-4628** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass der Import von Kunden mit E-Mail-Adressen in Großbuchstaben zu dem Fehler „Nicht definierter Array-Schlüssel“ führt, wenn die Kontofreigabe auf „Global“ festgelegt ist.
* **ACP2E-4665** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass untergeordnete Produkte von konfigurierbaren Produkten, die Videos in den Produktgalerien enthalten, nicht aufgeführt wurden, wenn sie über die REST-API angefordert wurden.
* **ACP2E-4732** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde ein Problem behoben, bei dem die partielle Indizierung für Kunden mit einer großen Anzahl von Aktualisierungen angehalten wurde, wenn die Spalte version_id in der Changelog-Tabelle ihren Höchstwert erreichte.
* **ACP2E-4763** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die Abfrage &quot;GraphQL customerOrders“ überhöhte Werte für „original_price_include_tax“ und „original_row_total_include_tax“ zurückgibt, wenn Katalogpreise auf „Inklusive Steuer“ festgelegt wurden, da die Steuer zweimal angewendet wurde.
* **ACSD-60989** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, dass das Ändern einer Spalte mit einem Fremdschlüssel über ein deklaratives Schema zu Fehlern in MariaDB führt.
* Aktualisierte Versionen: **ACSD-59280**, **ACSD-45255**, **ACSD-50336**, **ACSD-49737**, **ACSD-50849**, **ACSD-53750**, **ACSD-55031**, **ACSD-51819**, **ACSD-55628**, **ACSD-54965-V2**, **ACSD-56546**, **ACSD-61756**, **ACSD-68040**, **ACSD-62708**, **ACSD-63283**, **ACSD-64732**, **ACSD-65775**, **ACSD-66965**, **ACP2E-4050**
* Ersetzte Patches: **ACSD-58446**, **ACSD-67904**

## v1.1.77 {#v1-1-77}

* **ACSD-63687** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass falsche Preise angezeigt wurden, da der Redis-Cache nicht bereinigt werden kann.
* **ACSD-68341** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass das X-Magento-Vary-Cookie beim Laden von PDP mehrmals gesetzt wird, wenn mehrere Kundensegmente im Store erstellt werden.
* **ACSD-68537** (für Adobe Commerce >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die Checkout-Leistung mit zunehmender Anzahl der Kundensegmente nachließ.
* **ACSD-68664** (für Adobe Commerce >=2.4.6 &lt;2.4.9) - Es wurde das Problem behoben, dass die Vorschau des geplanten Updates fehlschlug, wenn versucht wurde, Inhalte für Stores mit benutzerdefinierten Domains in der Vorschau anzuzeigen.
* **ACSD-68759** (für Adobe Commerce und Magento Open Source >=2.4.4-p2 &lt;2.4.5 || >=2.4.5-p1 &lt;2.4.9) - Behebt das Problem, dass das Erstellen eines Kundenkontos bei Verwendung des arabischen Gebietsschemas fehlschlägt und das Geburtsdatum (DOB)-Attribut auf der Storefront angezeigt wird.
* **ACSD-68892** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass zwischenspeicherbare Seiten nicht ordnungsgemäß gespeichert oder aus dem Fastly-Cache bereitgestellt werden, was zu inkonsistentem Caching-Verhalten und verminderter Leistung führt.
* **ACSD-69016** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass der Sonderpreis nicht für Websites gilt, die in verschiedenen Zeitzonen erstellt wurden.
* **ACSD-69020** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, dass ein konfigurierbares Produkt automatisch in die PageBuilder-Produktkarusselllisten aufgenommen wird, wenn eines der untergeordneten Produkte die Filterbedingungen erfüllt.
* **ACSD-69237** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass die Anzahl der Einträge, die über die Cron-Aufträge sales_*_async_insert verarbeitet und eingefügt werden können, auf 100 pro Ausführung begrenzt ist.
* **ACSD-69311** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Behebt das Problem mit der falschen Steuerberechnung in Gutschriften beim Erstellen einer teilweisen Rückerstattung aus einer Rechnung, wenn eine vorherige Gutschrift auf der Bestellansichtsseite erstellt wurde.
* **ACSD-69351** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wird das Problem behoben, dass die Guthaben und Ablaufdaten von Geschenkgutscheinen nicht entsprechend dem zugewiesenen Website-Umfang angezeigt werden.
* **ACSD-69494** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt die Probleme bei asynchronen Rückerstattungsvorgängen, bei denen Rückerstattungsanfragen mit dem Parameter „is_online“ nicht korrekt verarbeitet werden.
* Aktualisierte Versionen: **ACSD-67250**
* Ersetzte Patches: **ACSD-62629**, **ACSD-66157**
* Veraltete Patches: **ACSD-66157**

## v1.1.76 {#v1-1-76}

* **ACSD-67091** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt den Fehler der maximalen Writeset-Größe, um die Bereinigung des Katalogregelproduktindex sicherzustellen, indem zwei Löschstrategien basierend auf dem Datenvolumen implementiert werden.
* **ACSD-67370** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt mehrere Probleme, bei denen falsche Preise für Bundle-Produkte in PDP/PLP und auf der Warenkorbseite für Geschäfte mit mehreren Währungen angezeigt wurden.
* **ACSD-68410** (für Adobe Commerce, B2B >=1.3.3 &lt;1.5.3) - Es wurde ein Problem behoben, bei dem durch die Platzierung einer Bestellung für ein verhandelbares Angebot fälschlicherweise zusätzliche Warenkorbpositionen zum Angebot hinzugefügt oder zusammengeführt wurden. Produkte werden jetzt korrekt zum Warenkorb hinzugefügt, nachdem der letzte Schritt des verhandelbaren Angebots-Checkouts verlassen wurde.
* **ACSD-69086** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass der Cron-Auftrag die Changelog-Tabellen nicht löschen konnte, was bei der Verarbeitung großer Datenmengen zu Abstürzen des Galera-Clusters führte.
* **ACSD-69115** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem Warenkorbfehler dem Admin-Benutzer beim Verwalten des Warenkorbs für einen Kunden, der einer nicht standardmäßigen Website zugewiesen wurde, nicht angezeigt wurden.
* **ACSD-69129** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7 || >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem das Löschen der standardmäßigen Basis-Website und die Verwendung der sekundären Website als Standard zu einem Fehler führte, wenn versucht wurde, den Stufenpreis für die sekundäre Website über die REST-API zu aktualisieren.
* **ACSD-69203** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem das Widget „Produktliste“ falsche Ergebnisse zurückgab, wenn mehrere Kategorien in der Kategoriebedingung aufgelistet wurden.
* **ACSD-69261** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem ein Warenkorbpreisregelcoupon, der für die einmalige Verwendung pro Kunde konfiguriert wurde, aufgrund einer falschen Handhabung des Attributs `times_used` in Szenarien mit Teilrechnung und Restmengenstornierung mehrfach wiederverwendet wurde.
* **ACSD-69308** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem Katalogpreisregeln nicht anwendbar waren, wenn `special_price` nur auf Website-Ebene (nicht in „Alle Store-Ansichten„) festgelegt wurde. Nach der Fehlerbehebung gelten die Katalogpreisregeln korrekt, indem zunächst der Standardspeicher der Website überprüft wird.
* **ACSD-69319** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem Bundle-Preise nicht richtig indiziert wurden, wenn untergeordnete Produkte unter benutzerdefinierten Quellen vorrätig waren.
* **ACSD-69325** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem das Produkt aufgrund der Änderung des SKU-Falls auf der Storefront nicht vorrätig erschien.
* **ACSD-69331** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem Ersteller von Inhalten in der Mediensammlung keine Ordner mit nur der Berechtigung `create_folder` erstellen konnten. Nach der Behebung können sie wie erwartet Ordner erstellen.
* **ACSD-69333** (für Adobe Commerce >=2.4.7 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem SKU-Änderungen für Produkte mit einem aktiven geplanten Update zulässig waren. Nach der Behebung werden SKU-Änderungen während aktiver Aktualisierungen verboten. Das Speichern schlägt mit einem eindeutigen Fehler fehl und das Feld „Admin SKU“ ist deaktiviert. Dadurch werden MSI-Inventarinkonsistenzen verhindert, die durch SKU-Änderungen während Staging-Rollbacks verursacht werden.
* **ACSD-69541** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem die Reduzierung der Produktmenge im Admin-Bereich auf weniger als die bereits im Warenkorb vorhandene Menge es unmöglich machte, die Produktmenge in diesem Warenkorb über GraphQL zu bearbeiten.
* Aktualisierte Versionen: **ACSD-46541**, **ACSD-53750**, **ACSD-66404**
* Ersetzte Patches: **ACSD-66404**, **ACSD-68499**

## v1.1.75 {#v1-1-75}

* **ACSD-68289** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wird ein Problem behoben, bei dem die Volltextsuche jetzt übereinstimmende Produkte zurückgibt, wenn die Mindestbedingung für die Übereinstimmung für alle durchsuchbaren Felder gemeinsam erfüllt ist, anstatt die Bedingung durch ein einzelnes Feld erfüllen zu müssen.
* **ACSD-68359** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem die Auswahl eines Stores während des Checkouts mit [!UICONTROL Pick in Store] aufgrund langer URLs, wenn sich viele Produkte im Warenkorb befinden, nicht mehr fehlschlug. Zuvor wurde ein *414-Fehler* ausgelöst, der durch zu lange URLs verursacht wurde, die während der Store-Auswahl generiert wurden, sodass Kundinnen und Kunden das Auschecken nicht abschließen konnten.
* **ACSD-68451** (für Adobe Commerce, B2B >=1.5.2-p1 &lt;1.5.3) - Behebt ein Problem bei mehreren Websites, bei denen sich ein Unternehmensadministrator auf einer Website anmeldet, ein nicht verwandtes Unternehmen auf einer anderen Website erstellt, aber fälschlicherweise mit diesem nicht verwandten Unternehmen verknüpft ist.
* **ACSD-68490** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass die Schaltfläche [!UICONTROL Add New Attribute] für Administratoren mit eingeschränkter Zugriffsberechtigung während der konfigurierbaren Produkterstellung angezeigt wurde.
* **ACSD-68517** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Behebt einen Fehler bei der erneuten Übermittlung von Formularen auf Katalogseiten und Katalogsuchseiten.
* **ACSD-68573** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass Kategorieberechtigungen nicht ordnungsgemäß auf Elemente der Kunden-Wunschliste angewendet wurden. Nach der Fehlerbehebung werden Elemente der Wunschliste sowohl im Web als auch in GraphQL ordnungsgemäß angezeigt und paginiert.
* **ACSD-68615** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, bei dem die CLI für die Ausgleichszahlung für Lagerreservierungen eine Ausnahme anzeigte, wenn die verarbeitete Kombination eine fehlende Auftrags-ID hatte.
* **ACSD-68793** (für Adobe Commerce, B2B >=1.5.1 &lt;1.5.3) - Es wurde ein Problem behoben, bei dem gültige Produkte fälschlicherweise zurückgewiesen wurden, wenn sie einem freigegebenen Katalog zugewiesen wurden.
* **ACSD-68925** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem die Antworten für GraphQL-Anfragen jetzt mit den GraphQL over HTTP-Spezifikationen übereinstimmen. Ein 4XX-Antwort-Code wird zurückgegeben, wenn die Anfrage nicht geparst werden kann, nicht autorisiert ist oder auf ein allgemeines Problem stößt. Wenn die Anfrage geparst wird und verarbeitet werden kann, wird ein Antwort-Code von 200 zurückgegeben.
* Aktualisierte Versionen: **MDVA-19640**, **ACSD-47910**, **ACSD-68040**, **ACSD-62965**
* Ersetzte Patches: **ACSD-62577**, **ACSD-68011**

## v1.1.74 {#v1-1-74}

* **ACSD-68636** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wird ein Problem behoben, bei dem der Name des Ladenbesitzers in den E-Mail-Kopfzeilen der Geschenkkarten nicht korrekt angezeigt wird, wenn die Rechnung aus einem anderen Geschäft erstellt wird.
* **ACSD-68430** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Es wird ein Problem behoben, bei dem das Speichern einer Kunden- oder Kundenadresse fehlschlägt, wenn der Datensatz mehrere Attributoptionen enthält, die aus der Attributkonfiguration gelöscht wurden.
* **ACSD-68499** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wird ein Problem behoben, bei dem die GraphQL-Mutation `updateCartItems` eine falsche Erfolgsantwort zurückgibt, wenn Mengen aktualisiert werden, die die verfügbaren Lagerbestände überschreiten, was zu überhöhten Mengen und Gesamtwerten führt.
* **ACSD-68810** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem eine Bestellung einem Kunden zugewiesen wurde, der auf einer anderen Website erstellt wurde, trotz der Konfiguration von **[!UICONTROL Customer Account Sharing]**.
* Aktualisierte Versionen: **ACSD-49737**, **ACSD-57003-V2**
* Ersetzte Patches: **ACSD-61969**

## v1.1.73 {#v1-1-73}

* **ACSD-67171** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass B2B-Benutzende eine *[!UICONTROL Access Denied]*-Seite sehen, wenn ihre Sitzung abgelaufen ist oder während des Auscheckens entfernt wurde.
* **ACSD-67908** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass JS-Dateien in Setups mit mehreren Speichern nicht ordnungsgemäß zusammengeführt werden konnten.
* **ACSD-68190** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Behebt das Problem, dass Rabatte nicht angewendet werden, angewendete Rabatte in der GraphQL-Warenkorbansicht-Antwort nicht korrekt angezeigt werden und Nicht-Couponrabatte beim Entfernen eines Couponrabatts entfernt werden.
* **ACSD-68206** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Behebt den Fehler bei der Verwendung des GraphQL-Anwendungsservers mit der Funktion **[!UICONTROL Rate Limiting]**, wobei die Erweiterung [!DNL PHP Redis] installiert ist.
* **ACSD-68356** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem eine GraphQL-Warenkorbabfrage einen falschen Rabattbetrag für virtuelle Angebote zurückgab.
* **ACSD-68391** (für Adobe Commerce >=2.4.6-p10 &lt;2.4.9) - Es wurde das Problem behoben, bei dem kategoriespezifische Berechtigungen in **[!UICONTROL Quick Order]** und **[!UICONTROL Requisition Lists]** nicht korrekt angewendet wurden.
* **ACSD-68400** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die Menge der virtuellen Geschenkkarte nicht korrekt in der Inventarreservierungstabelle wiedergegeben wurde.

## v1.1.72 {#v1-1-72}

* **ACSD-68040** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die Leistung der Frontend-Suchseite auf [!DNL MariaDB] 10.6 und 11.4 mit vielen historischen Suchanfragen abnimmt.
* **ACSD-67941** (für Adobe Commerce und Magento Open Source >=2.4.7-p1 &lt;2.4.8) - Es wurde das Problem behoben, bei dem GraphQL-Anfragen mit unbekannten Filternamen PHP-Ausnahmeprotokolle verursachen.
* **ACSD-68064** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass das Erstellen geplanter Aktualisierungen in Umgebungen mit einer hohen Anzahl verschachtelter Kategorien zu doppelten Einträgen führt.
* **ACSD-66807** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass in der Tabelle `report_viewed_product_index` eine falsche Anzahl von Produktseitenansichten angezeigt wird.
* **ACSD-67383** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die Verwendung von **[!UICONTROL Login as Customer]** mit zwei Unternehmensadministratorkonten in derselben Sitzung zu einem *Fehler &#39;Keine solche Entität mit cartId*&#39; führt.
* **ACSD-67518** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die erweiterte Berichterstellung doppelte Kopfzeilen generiert, wenn die Zeilenanzahl die Batch-Größe überschreitet.
* **ACSD-67639** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass das Erstellen einer Gutschrift für Bundle-Produkte fehlschlug, wobei die **[!UICONTROL Dynamic Price]** auf *Nein* gesetzt war.
* **ACSD-67696** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass `media_gallery` Einträge nach einer Cache-Leerung nicht im Warenkorb-GraphQL-Produktknoten zurückgegeben wurden.
* **ACSD-67946** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, bei dem bei Warenkorbaktualisierungen doppelte Fehlerbanner angezeigt wurden.
* **ACSD-68011** (für Adobe Commerce, B2B >=1.5.1 &lt;1.5.3) - Es wurde das Problem behoben, dass nicht vorhandene SKUs über die `/V1/sharedCatalog/:id/assignProducts` [!DNL REST]-API einem freigegebenen Katalog zugewiesen werden können.
* **ACSD-68118** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.9) - Es wird das Problem behoben, bei dem die GraphQL-Abfrage `customerCart` Produktattributwerte zurückgibt, die nicht die Store-Kopfzeile widerspiegeln, was zu inkonsistenter Lokalisierung führt.
* **ACSD-68092** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass Bundle-Produktoptionen nach mehreren Speichervorgängen aufgrund einer nicht ordnungsgemäßen Synchronisierung zwischen geplanten Aktualisierungen und Basisproduktdaten verloren gehen.
* **ACSD-67424** (für Adobe Commerce, B2B >=1.5.0 &lt;1.5.3) - Es wird das Problem behoben, bei dem der Wert `updated_at` in der `GET /carts/search` [!DNL REST]-API-Antwort nicht mit dem in **[!UICONTROL Admin panel]** angezeigten Wert übereinstimmt, wenn verhandelbare Anführungszeichen verwendet werden.
* **ACSD-67187** (für Adobe Commerce, B2B >=1.5.1 &lt;1.5.3) - Es wurde das Problem behoben, bei dem Admin-Benutzer, die auf nicht standardmäßige Websites beschränkt sind, den Fehler *Erstellen Sie mindestens einen öffentlichen freigegebenen Katalog, um fortzufahren*, und können nicht auf die Schaltfläche **[!UICONTROL Add New Company]** im Unternehmensraster zugreifen.
* Aktualisierte Versionen: **ACSD-49737**, **ACSD-53750**, **ACSD-51819**, **ACSD-55566**, **ACSD-62965**, **ACSD-63323**, **ACSD-63406**, **ACSD-66139**, **ACSD-66404**, **ACSD-67659**, **ACSD-66301**
* Ersetzte Patches: **ACSD-62577**, **ACSD-63325**, **ACSD-67102**

## v1.1.71 {#v1-1-71}

* **ACSD-60624** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass **[!UICONTROL Upload Image]** bei leeren Inhalten in [!UICONTROL Image], [!UICONTROL Banner] und [!UICONTROL Slider] Abschnitten in Page Builder nicht funktioniert.
* **ACSD-67089** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Behebt das Paginierungsproblem in der `inventory/export-stock-salable-qty`-API, das `total_count` fälschlicherweise auf die Seitengröße beschränkt.
* **ACSD-67093** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem das Abrufen von Bestellungen über GraphQL mithilfe des Datumsbereichsfilters falsche Ergebnisse zurückgibt.
* **ACSD-67459** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass Produkte mit Beschreibungen, die länger als 65.536 Zeichen sind, nicht importiert werden können.
* **ACSD-67603** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, dass die Sitemap-Generierung für Produkte mit aktivierter Bildeinbindung zu langen Verarbeitungszeiten führte.
* **ACSD-67643** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem doppelte Einträge bei geplanten Aktualisierungen in Umgebungen mit einer hohen Anzahl verschachtelter Kategorien erstellt wurden.
* **ACSD-67652** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem der Bundle-Produktstatus in GraphQL-Aufrufen auch dann als nicht vorrätig zurückgegeben wird, wenn untergeordnete und übergeordnete Produkte vorrätig sind.
* **ACSD-67904** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass keine Bestellungen aufgegeben werden können, wenn der Stadtname Ziffern (0-9), kaufmännisches Und-Zeichen (&amp;), Punkte (.) oder Klammern () enthält.
* Ersetzte Patches: **ACSD-61322**, **ACSD-65848**

## v1.1.70 {#v1-1-70}

* **AC-15210** (für Adobe Commerce und Magento Open Source >=2.4.6-p3 &lt;2.4.9) - Migriert die USPS-Integration von den veralteten Web-Tools-APIs auf die neuen RESTful-USPS-APIs.
* **ACSD-67102** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt das Problem, dass das Adobe Commerce-Backend **[!UICONTROL Categories]** sehr langsam lädt.
* **ACSD-66120** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass [!DNL GraphQL] Rabattprozentsätze und Grundpreise fälschlicherweise anzeigt, wenn Katalogpreise so konfiguriert sind, dass sie Steuern enthalten.
* **ACSD-66157** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass der Sonderpreis für Websites, die in verschiedenen Zeitzonen erstellt wurden, nicht wirksam wird.
* **ACSD-67659** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde ein Problem behoben, bei dem übersetzte Fehlermeldungen einen NICHT DEFINIERTEN Fehlercode zurückgaben.
* **ACSD-67166** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wird das Problem behoben, dass die Abfrage `cataloginventory_stock_status` beim Laden eines Angebots in der Storefront mehrmals ausgeführt wird, was zu redundanten Datenbankaufrufen führt.
* **ACSD-67289** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass der reguläre Preis nicht angezeigt wird, wenn ein Sonderpreis angewendet wird.
* **ACSD-67686** (für Adobe Commerce und Magento Open Source >=2.4.4-p15 &lt;2.4.5 || >=2.4.5-p14 &lt;2.4.6 || >=2.4.6-p12 &lt;2.4.7) - Behebt das Problem, dass beim Senden einer leeren [!DNL GraphQL]-Anfrage ein `Syntax Error: Unexpected <EOF>`-Fehler auftritt.
* **ACSD-67250** (für Adobe Commerce >=2.4.7-p4 &lt;2.4.8) - Es wurde das Problem behoben, dass beim Speichervorgang **[!UICONTROL Shared Catalog]** alle Elemente und nicht nur die betroffenen aktualisiert wurden, wodurch die Leistung verbessert wurde, indem unnötige Vorgänge vermieden wurden.
* **ACSD-67030** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wird das Problem behoben, bei dem die Zuweisung einfacher Produkte zu einem konfigurierbaren Produkt aufgehoben wird, wenn sie von einem Administrator mit eingeschränkter Rolle bearbeitet werden.
* Aktualisierte Versionen: **ACSD-54095**, **ACSD-51636**, **ACSD-51739**, **ACSD-66093**
* Ersetzte Patches: **ACSD-62415**

## v1.1.69 {#v1-1-69}

* **AC-15223** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt ein Problem in 2.4.8 Storefront, bei dem die Seite nach dem Wechsel des Stores aus dem Cache bereitgestellt wird und nicht den ausgewählten Store widerspiegelt.
* **ACP2E-3731** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass Produktexporte mit **[!UICONTROL Catalog, Search]** Sichtbarkeit fälschlicherweise Datensätze aus anderen Store-Ansichten in Multi-Store-Umgebungen enthalten.
* **ACP2E-3767** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass die letzte Bundle-Option in einem Bundle-Produkt nicht entfernt werden konnte.
* **ACP2E-3964** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde ein Problem behoben, bei dem untergeordnete Produkte von konfigurierbaren Produkten nicht über die REST-API aufgelistet werden konnten, wenn ein Video in der Galerie festgelegt wurde.
* **ACP2E-3977** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass das Feld **[!UICONTROL Cap Reward Points Balance At]** beim Festlegen von [!UICONTROL Rewards Points Balance Redemption Threshold] nicht leer sein darf und einen Validierungsfehler verursacht.
* **ACP2E-4050** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Behebt das Problem, dass die Regeln zum Warenkorbpreis nicht korrekt für Produkte mit mehreren Sendungen angewendet werden, wenn das Bundle-Produkt verwendet wird und Unterauswahlbedingungen mit aktiviertem kostenlosen Versand verwendet werden.
* **ACSD-56226** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass READ-Abfragen am Slave-Knoten veraltete Daten zurückgeben, wenn das Flag `synchronous_replication` aktiviert ist.
* **ACSD-57477** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Verarbeitung von Verkaufsregeln bei Anfragen im Zusammenhang mit dem Warenkorb zu langsamer Leistung führt.
* **ACSD-58108** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, bei dem der fehlende Verknüpfungstabellenname in der ursprünglichen Abruftabelle zu Fehlern mit der benutzerdefinierten Modulerweiterung SQL im Reihenfolgen-Raster führte.
* **ACSD-65983** (für Adobe Commerce >=2.4.6-p10 &lt;2.4.9) - Es wird das Problem behoben, bei dem die Neukonfiguration eines gebündelten Produktangebots im Admin-Backend einen Fehler auslöst.
* **ACSD-66149** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem der IPN-Handler für nicht unterstützte oder unbekannte IPN-Typen einen *500*-Fehler zurückgibt.
* **ACSD-66153** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wird das Problem behoben, dass eine Seite einen *500*-Fehler zurückgibt, der auf die Zwischenspeicherung einer falschen Layout-Struktur zurückzuführen ist.
* **ACSD-66302** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass Wunschlistenelemente fälschlicherweise nach Store-ID gefiltert werden, anstatt nach Website gefiltert zu werden.
* **ACSD-66311** (für Adobe Commerce >=2.4.6-p9 &lt;2.4.9) - Es wurde das Problem behoben, dass das Unternehmensraster für Admin-Benutzer mit eingeschränktem Website-Zugriff langsam geladen wurde.
* **ACSD-66404** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass der Cron-Auftrag beim Löschen von Changelog-Tabellen fehlschlägt, was bei der Verarbeitung großer Datenmengen zu [!DNL Galera Cluster] Abstürzen führte.
* **ACSD-66952** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Behebt das Problem, dass der Cache bei jedem PLP- oder Warenkorbbesuch gelöscht wird, was zu Leistungsaufwand führt, wenn eine Zielregel festgelegt wird.
* **ACSD-67264** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die Layouts von Bundles und herunterladbaren Produktseiten auf allen Geräten inkonsistent sind.
* **ACSD-67347** (für Adobe Commerce und Magento Open Source >=2.4.5-p11 &lt;2.4.6) - Es wurde ein Problem behoben, bei dem die Bestellung mit *Die Sperre* aufgrund von Coupons mit Sonderzeichen und aktivierter Dateisperrung nicht aktiviert werden konnte.
* Ersetzte Patches: **ACP2E-3841**

## v1.1.68 {#v1-1-68}

* **ACSD-58131** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, durch das das Vorhandensein eines 0-Byte-Bildes in der Mediensammlung verhinderte, dass alle Bilder im Verzeichnis angezeigt oder ausgewählt wurden.
* **ACSD-62415** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass Kategorien vom Adobe Commerce-Backend nur sehr langsam geladen werden.
* **ACSD-66082** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.9) - Es wurde das Problem behoben, dass es nicht möglich war, das Musterbild eines Produkts durch Produktimport zu aktualisieren.
* **ACSD-66179** (für Adobe Commerce und Magento Open Source >=2.4.4-p11 &lt;2.4.5 || >=2.4.5-p10 &lt;2.4.6 || >=2.4.6-p8 &lt;2.4.7 || >=2.4.7-p3 &lt;2.4.9) - Es wurde das Problem behoben, bei dem die Stornierung einer Rechnung, die mit dem Zahlungstyp „Nicht erfasst“ erstellt wurde, zu einer 404-Fehlerseite führte.
* **ACSD-66865** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass beim Speichern von Katalogpreisregeln Indexer ungültig gemacht wurden und eine Alternative zur Neuindizierung nur betroffener Produkte bereitgestellt wurde.
* **ACSD-66963** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die `estimateTotals`-Mutation bei Anwendung eines Rabattcodes auf einen Warenkorb mit virtuellen Produkten den Wert Null zurückgab.
* **ACSD-67039** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass aufgrund der Validierung des `rp_token` Systemattributs keine Kundendatensätze gespeichert wurden und die Diakritik-Validierung jetzt nur mehr auf die resultierende Kunden-E-Mail angewendet wird.
* **ACSD-62146** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Behebt das Problem, dass die ausgewählte Rechnungsadresse auf der Kaufbestätigungsseite verschwindet, wenn die Adresssuche aktiviert ist und „Limit für Kundenadressen“ auf 1 gesetzt ist.
* **ACSD-65938** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass E-Mails mit Geschenkkarten auch dann gesendet wurden, wenn die Rechnungserstellung fehlgeschlagen war.
* **ACSD-66072** (für Adobe Commerce >=2.4.6 &lt;2.4.9) - Es wurde das Problem behoben, bei dem verwandte Produkte aufgrund eines internen Serverfehlers, wenn „Zugehörige Produktregeln“ konfiguriert wurden, nicht über GraphQL auf der Produktdetailseite zurückgegeben wurden.
* **ACSD-66233** (für Adobe Commerce >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass Admin-Benutzer aufgrund des fehlgeschlagenen Ladens des Popup-Fensters „Produkt hinzufügen“ keine Produkte zu einer Kategorie hinzufügen konnten.
* **ACSD-66889** (für Adobe Commerce >=2.4.4 &lt;2.4.6) - Korrigiert eine veraltete Codezeile mit ordnungsgemäßer Struktur, um einen erfolgreichen Abschluss des Inventar-Indexerprozesses sicherzustellen.
* **ACSD-66965** (für Adobe Commerce B2B >=1.5.0 &lt;1.5.3) - Behebt das Problem mit der Druckoption „Anforderungsliste“, das einen Fehler verursacht hat.
* **ACSD-66506** (für Adobe Commerce B2B >=1.5.0 &lt;1.5.3) - Behebt den Backend-Fehler, der auftrat, wenn zuvor zugewiesene Produkte eines freigegebenen Katalogs gelöscht und neue Produkte zugewiesen wurden.
* **ACSD-66417** (für Braintree 4.6.1) - Es wurde ein Problem behoben, bei dem im Kundenauftragsraster ein Fehler ausgegeben wurde, wenn versucht wurde, Bestellungen nach Datum zu filtern.
* Aktualisierte Versionen: **ACSD-60590**, **ACP2E-3705**
* Ersetzte Patches: **ACSD-57003**, **ACSD-66434**

## v1.1.67 {#v1-1-67}

* **ACSD-65935** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die GraphQL-Abfrage `customerOrders` beim Löschen eines Produkts einen internen Server-Fehler zurückgab.
* **ACSD-66049** (für Adobe Commerce und Magento Open Source >=2.4.5-p3 &lt;2.4.6 || >=2.4.7 &lt;2.4.9) - Behebt das Problem, dass nicht englische Storefronts aufgrund der ICU-Bibliotheksversion falsche Preise anzeigen.
* **ACSD-66084** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, bei dem `row_total_incl_tax` in der Antwort der Auftrags-API als Restwert von nahezu null anstelle von 0,00 für vollständig reduzierte Elemente zurückgegeben wurde.
* **ACSD-66118** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass bei Aktualisierung des Store-Ansichtscodes [!UICONTROL Design Configuration] Einstellungen gelöscht wurden, wenn der Konfigurations-Cache nicht aktualisiert wurde.
* **ACSD-66139** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem GraphQL-Aufrufe zum Aufgeben einer Bestellung für einen nicht vorhandenen oder inaktiven Warenkorb einen *UNDEFINIERTEN*-Fehlercode zurückgaben.
* **ACSD-66301** (für Adobe Commerce und Magento Open Source >=2.4.6-p9 &lt;2.4.7 || >=2.4.7-p4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die Verschiebung von Produkten von einer Bestellung zurück in den Warenkorb im Admin zu einer Mengenabweichung führte.
* **ACSD-66434** (für Adobe Commerce >=2.4.6-p8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem die Kunden-ID in den GraphQL-Abfragen des Unternehmens fehlte.
* **ACSD-66441** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Es wurde das Problem behoben, dass die Storefront beim Indizieren konfigurierbarer Produkte für ein Multi-Store-Setup in der mehrschichtigen Navigation falsche Indexdaten anzeigt.
* **AC-14984** (für Adobe Commerce und Magento Open Source >=2.4.6-p10 &lt;2.4.7 || >=2.4.8 &lt;2.4.9) - Behebt den Fehler *Ungültiger Frame-Typ 21* bei RabbitMQ-SSL-Verbindung.
* **AC-14985** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Behebt das Problem, dass E-Mails nicht gesendet werden, wenn der externe `smtp` -Server mit aktiviertem TLS verwendet wird.
* Aktualisierte Versionen: **MDVA-12304**, **ACSD-47920**, **ACSD-56447**, **ACSD-61845**, **ACSD-64118**

## v1.1.66 {#v1-1-66}

* **ACP2E-3789** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.9) - Es wurde das Problem behoben, dass beim Aktualisieren eines Produkts über [!DNL WebAPI] duplizierte Mediendateien eine Medien-ID bereitgestellt wurde.
* **ACP2E-3918** (für Adobe Commerce >=2.4.5 &lt;2.4.9) - Behebt das Problem, dass der Checkout für angemeldete Firmenkunden, die eine Abholung im Geschäft ohne standardmäßige Rechnungsadresse verwenden, fehlgeschlagen ist.
* **ACSD-65750** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, dass die GraphQL `route`-Abfrage in den Inhaltstypen von Page Builder-Produkten Produkte in nicht ordnungsgemäßer Reihenfolge zurückgab.
* **ACSD-65775** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, bei dem die API-Auftragsdetails für [!DNL REST] falsche `base_row_total`- und `row_total`-Werte zurückgaben, wenn mehrere Mengen desselben Elements bestellt wurden.
* **ACSD-65777** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass in der `MediaGallery` GraphQL-Anfrage das Feld `types` für Produktbildtypen fehlte.
* **ACSD-65848** (für Adobe Commerce und Magento Open Source >=2.4.8 &lt;2.4.9) - Es wurde das Problem behoben, dass die Gesamtproduktzahl in einer Kategorie mithilfe einer Unterauswahl berechnet wurde, indem die Methode so umgestaltet wurde, dass stattdessen ein Join verwendet wird.
* **ACSD-65913** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.9) - Es wurde das Problem behoben, bei dem [!DNL OpenSearch] einen *Illegal_Argument_Exception*-Fehler für Kategorien mit Produkten desselben Preises ausgab.
* **ACSD-66041** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass Postcodes in Irland (IE) aufgrund einer fehlenden `CountryID` nicht nach Abholorten durchsucht werden konnten.
* **ACSD-66212** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass der doppelte Import einer CSV-Kundendatei beim zweiten und nachfolgenden Versuch zu Fehlern führte.
* Aktualisierte Versionen: **MDVA-12304**, **MDVA-19640**, **ACP2E-3841**, **ACSD-65100**, **ACSD-65787**, **ACP2E-3753**, **ACSD-65202**, **ACSD-65331**, **ACSD-65822**

## v1.1.65 {#v1-1-65}

* **ACP2E-3753** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass E-Mails zu Produktwarnungen in einer Multi-Store-Einrichtung immer mit dem Standarddesign gesendet wurden, unabhängig von der Store- oder Design-Konfiguration.
* **ACSD-64118** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wird das Problem behoben, bei dem gleichzeitige Anfragen zum Speichern und Aktualisieren desselben Produkts zu Dateninkonsistenz oder duplizierten Produkten führen.
* **ACSD-64813** (für Adobe Commerce >=2.4.4 &lt;2.4.9) - Es wurde das Problem behoben, dass das Aufheben der Zuweisung von Kategorien in einem [!DNL B2B] freigegebenen Katalog über die API [!DNL REST] zu lange dauert oder bei großen Katalogen zu lange dauert.
* **ACSD-65202** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass auf der Seite „Mein Konto“ keine aktuellen Bestellungen aus anderen Store-Ansichten innerhalb desselben Stores angezeigt wurden.
* **ACSD-65254** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Kundinnen und Kunden keine E-Mail-Benachrichtigungen erhalten hatten, nachdem sie ihre E-Mail-Adressen in ihren Konten mit der `updateCustomerEmail` [!DNL GraphQL]-Mutation aktualisiert hatten.
* **ACSD-65331** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem der ausgewählte Store in [!UICONTROL Pick in Store] gelöscht wurde, nachdem wiederholt zur Kaufbestätigungsseite navigiert worden war.
* **ACSD-65822** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Bundle und konfigurierbare Produktmengen im Warenkorbbereich unter [!UICONTROL Customer's Activities] nicht korrekt angezeigt wurden.
* **ACSD-66093** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem E-Mail-Adressen in die Felder [!UICONTROL First Name] und [!UICONTROL Last Name] des Gastkunden eingegeben werden konnten, was zu ungültigen E-Mails zur Bestellbestätigung führte.
* Aktualisierte Versionen: **ACSD-51291**
* Ersetzte Patches: **ACSD-61522**

## v1.1.64 {#v1-1-64}

* **ACP2E-3838** (für Adobe Commerce und Magento Open Source >=2.4.4-p9 &lt;2.4.4-p13 || >=2.4.5-p8 &lt;2.4.5-p12 || >=2.4.6-p6 &lt;2.4.6-p10 || >=2.4.7 &lt;2.4.7-p5) - Behebt das Problem, bei dem [!DNL Page Builder] CORS-Fehler das Speichern von Änderungen im Admin-Panel im Produktionsmodus verhindern.
* **ACP2E-3841** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Es wurde das Problem behoben, dass Warenkorbpreisregeln für Produkte mit mehreren Sendungen nicht korrekt angewendet wurden, wenn Bedingungen zur Unterauswahl verwendet werden und der kostenlose Versand aktiviert ist.
* **ACSD-63139** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem der Produktexport fehlschlägt, wenn Produktattribute Tausende von Optionswerten enthalten.
* **ACSD-65100** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, bei dem das Entfernen der Werte für [!UICONTROL Maximum Width] und [!UICONTROL Maximum Height] in der Konfiguration [!UICONTROL Media Gallery Image Optimization] einen Fehler während des Bildoptimierungsprozesses verursacht.
* **ACSD-65127** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die Aktivierung der JavaScript-Minimierung im Produktionsmodus dazu führte, dass [!DNL TinyMCE] 6 Fehler in der Browser-Konsole generierte, die die Funktionalität und das Benutzererlebnis beeinträchtigten.
* **ACSD-65787** (für Adobe Commerce und Magento Open Source >=2.4.7-p5 &lt;2.4.8) - Es wurde das Problem behoben, dass die SchemaBuilder-Klasse bei der Schemaerstellung oder bei Aktualisierungen aufgrund eines nicht definierten Array-Schlüssels „column“ bei der Verarbeitung von Tabellendaten abstürzt.
* **ACSD-65223** (für Adobe Commerce, B2B 1.5.1) - Es wurde das Problem behoben, bei dem manuell ausgewählte Bedingungen und Vereinbarungen für [!DNL B2B] Bestellungen zu einem Fehler führten.
* **ACSD-65540** (für Adobe Commerce, B2B 1.5.2) - Es wird das Problem behoben, bei dem ein SQL-Syntaxfehler auftritt, da die Funktion `REGEXP_LIKE` beim Aktualisieren der Tabelle `company_structure` nicht vorhanden ist.
* **ACSD-65684** (für Adobe Commerce, B2B 1.5.2) - Behebt das Leistungsproblem, bei dem das Upgrade des Moduls `Magento_Company` nach der Aktualisierung auf [!DNL B2B] 1.5.2 bei der Verarbeitung einer großen Anzahl von Datensätzen (~100.000+) in der Tabelle `company_structure` übermäßig lange dauerte.
* Aktualisierte Versionen: **ACSD-48234**, **ACSD-51819**, **ACSD-57570**, **ACSD-56415**

## v1.1.63 {#v1-1-63}

* **ACSD-64627** (für Adobe Commerce >=2.4.6-p8 &lt;2.4.8) - Es wurde das Problem behoben, dass benutzerdefinierte Kundenattribute beim Hinzufügen oder Bearbeiten von Benutzern in der Unternehmensstruktur nicht gespeichert werden können.
* **ACSD-64753** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass der vorausgewählte Store in „Pick-up in Store“ nicht aktualisiert wird, wenn sich die Lieferadresse ändert, selbst wenn er sich außerhalb des Ladenradius befindet.
* **ACSD-65195** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die GraphQL-Mutation `createCompany` einen Fehler für ein Land ohne erforderliche Region auslöst.
* **LYNX-839** (für Adobe Commerce 2.4.8) - Informationen zu Kundengruppen, Segmenten und Werberegeln wurden über GraphQL nicht mehr bereitgestellt.
* Aktualisierte Versionen: **MDVA-12304**, **ACSD-48234**, **ACSD-58054**

## v1.1.62 {#v1-1-62}

* **ACSD-63406** (für Adobe Commerce und Magento Open Source >=2.4.4-p9 &lt;2.4.5 || >=2.4.5-p8 &lt;2.4.6 || >=2.4.6-p6 &lt;2.4.8) - Behebt das Problem, dass abgelaufene persistente Anführungszeichen von keinem Cron-Auftrag gelöscht werden, wenn der `persistent_clear_expired` Cron-Auftrag ausgeführt wird.
* **ACSD-63520** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass Bilder, die über **[!UICONTROL Configurations]** im Admin-Bedienfeld hinzugefügt wurden, nicht die maximale Upload-Größe erfüllten.
* **ACSD-64523** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem es möglich war, neue Produkte ohne Namen über den Importvorgang (Admin oder API) zu erstellen, wodurch die Admin-Benutzeroberfläche beschädigt und ungültige Produkte erzeugt wurden.
* **ACSD-64532** (für Adobe Commerce und Magento Open Source >=2.4.6-p2 &lt;2.4.8) - Es wird das Problem behoben, bei dem eine auf „false“ gesetzte ENV-Variable als Zeichenfolge „false“ und nicht als boolescher Wert „false“ behandelt wird.
* **ACSD-64592** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass der Anforderungs-Link aus der E-Mail für eine Geschenkkarte in nicht standardmäßigen Geschäften den Geschenkkartenanspruch immer auf die Standard-Website umleitete.
* **ACSD-65164** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die Fehlermeldung *Einige der ausgewählten Elementoptionen derzeit nicht verfügbar sind*, wenn ein konfigurierbares Produkt mit einer einzigen benutzerdefinierten Kontrollkästchenoption neu angeordnet wurde.
* **ACSD-64732** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Controller von Drittanbietern nicht korrekt mit Kundensegmenten zwischengespeichert wurden.

## v1.1.61 {#v1-1-61}

* **ACP2E-3689** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt mehrere Probleme mit der Anzeige der Kategoriestruktur auf tieferen Ebenen und spiegelt Anker-/Nicht-Anker-Beziehungen wider.
* **ACP2E-3705** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wurde ein Problem behoben, bei dem die `indexer_update_all_views` Cron-Ausführung fehlschlug, wenn `MAGE_INDEXER_THREADS_COUNT` festgelegt wurde.
* **ACSD-63883** (für Adobe Commerce >=2.4.4 &lt;2.4.7-p4) - Behebt das Problem, dass die Anforderungsliste in der GraphQL-Antwort eine falsche `items_count` zurückgibt.
* **ACSD-63974** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass das Laden der Anforderungslistenseite bei zu vielen Elementen zu viel Zeit in Anspruch nimmt, indem dem Anforderungslistenraster in der Storefront eine Paginierungsfunktion hinzugefügt wird, die nur Teile von Datensätzen anzeigt, die auf die Anzahl der Datensätze pro Seite beschränkt sind, anstatt alle Datensätze gleichzeitig.
* **ACSD-64178** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, dass die Seite zur Bearbeitung von Attributsätzen langsam geladen wird, wenn Tausende von Produktattributen vorhanden sind.
* **ACSD-64209** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, dass der Cron-Scheduler alle verhandelbaren Anführungszeichen abruft, ohne diejenigen mit dem Status **[!UICONTROL ordered]** auszuschließen, wodurch eine E-Mail oder E-Mails ausgelöst werden.
* **ACSD-64431** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Die `placeOrder`-Mutation, die die Couponcode-Informationen in der Anfrage enthält, löst keinen internen Fehler mehr aus, sondern zeigt stattdessen an, dass die Bestellung erfolgreich aufgegeben wurde.
* **ACSD-64467** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem der WYSIWYG-Editor nach dem Speichern einer Kategoriebeschreibung auf Store-Ansichtsebene leer erscheint.
* **ACSD-64546** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, bei dem eine allgemeine Fehlermeldung in der Benutzeroberfläche und eine *Ausnahme von Array in String-Konvertierung* während der Erstellung der UPS-Versandkennzeichnung in den Protokollen gespeichert wird, sodass sichergestellt ist, dass der eigentliche Fehler in der Benutzeroberfläche angezeigt und die richtige Fehlermeldung in den Protokollen gespeichert wird.
* **ACSD-64684** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem beim Bearbeiten und Speichern einer Geschenkkarte mit einem Wert größer als *999* aufgrund eines Kommas (Tausendertrennzeichen) in der Zahl *1.000 (1.000)* ein Validierungsfehler auftritt.
* Aktualisierte Versionen: **ACSD-49392**, **ACSD-50368**, **ACSD-51819**, **ACSD-54966-V2**, **ACSD-57003**, **ACSD-62979**, **ACSD-64112**
* Ersetzte Patches: **ACSD-49392**, **ACSD-58739**, **ACSD-62689**, **ACSD-64112**
* Veraltete Patches: **ACSD-46192**, **ACSD-52133**

## v1.1.60 {#v1-1-60}

* **ACSD-63323** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem die Option **[!UICONTROL Select All]** nicht funktioniert, wenn Produkte zu einer Kategorie hinzugefügt werden. Darüber hinaus wird sichergestellt, dass die Paginierung und die Beschriftung der Datensatzanzahl korrekt funktionieren, wenn Produkte über das Popup-Raster zu einer Kategorie hinzugefügt werden.
* **ACSD-63992** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde ein Problem behoben, bei dem eine Warenkorbpreisregel mit einem Coupon und einer Bedingung, die auf einer Versandmethode basiert, nicht über die Admin-Benutzeroberfläche korrekt angewendet werden kann.
* **ACSD-64111** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, bei dem beim Festlegen verschachtelter Bedingungen für eine Produktkomponente in [!DNL Page Builder] ein Fehler auftritt.
* **ACSD-64137** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die Suche nach Abholorten nach Postleitzahl bei der niederländischen Lokalisierung nicht richtig funktionierte.
* **ACSD-64149** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass ein Kundensegment mit einer Datumsbereichsbedingung gespeichert werden kann, wenn nur eines der Daten bearbeitet wird.
* Aktualisierte Versionen: **MDVA-12304**, **ACSD-45049**, **MDVA-43824**, **ACSD-46192**, **ACSD-50368**, **ACSD-52133**, **ACSD-47657**, **ACSD-51819**, **ACSD-54966-V2**, **ACSD-55628**, **ACSD-45049**, **ACSD-63242**

## v1.1.59 {#v1-1-59}

* **ACSD-63454** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem der Standardwert für ein Dropdown-Attribut und Attribute mit Mehrfachauswahl nicht ordnungsgemäß in der Datenbank gespeichert wird.
* **ACSD-63574** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Es wurde das Problem behoben, bei dem das Hinzufügen einer Bundle-Produktliste zu einem Block über den Page Builder zu einem Fehler führte.
* **ACSD-63793** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Behebt das Problem, wenn sich Importprozesse auf verschiedenen Browser-Registerkarten gegenseitig beeinflussen.
* **ACSD-64113** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Behebt das Problem, das beim Hochladen von Bildern mit einer im Vergleich zur Bildhöhe relativ geringen Breite (oder umgekehrt) über die Mediensammlung zu Fehlern in der Admin-Instanz führt.
* **ACSD-64212** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Es wird das Problem behoben, dass eine Bestellung keinem Kundenkonto zugeordnet ist, wenn das Konto nach der Bestellung über GraphQL erstellt wird.
* **ACSD-63469** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass Festbetragsrabatte für den gesamten Warenkorb nicht ordnungsgemäß angewendet wurden, wenn mehr als eine Regel angewendet wurde.
* **ACSD-63870** (für Adobe Commerce >=2.4.4 &lt;2.4.4-p11) - Behebt das Problem, dass ein Firmenkunde nicht ordnungsgemäß abgemeldet wurde, wenn sich der Unternehmensstatus während der aktiven Kundensitzung ändert.
* **ACSD-64112** (für Adobe Commerce >=2.4.5 &lt;2.4.8) - Es wird ein Problem behoben, bei dem die `indexer_update_all_views` Cron-Ausführung fehlschlägt, wenn `MAGE_INDEXER_THREADS_COUNT` festgelegt ist.
* Aktualisierte Versionen: **ACSD-61622**
* Ersetzte Patches: **ACSD-61553**
* Veraltete Patches: **ACSD-61199**

## v1.1.58 {#v1-1-58}

* **ACSD-48570** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die Seite zum Zurücksetzen des Kennworts nicht erreicht werden konnte, indem auf den Link zum Zurücksetzen des Kennworts geklickt wurde, wenn **Store-Code zu URLs hinzufügen** *aktiviert* war, was zuvor dazu führte, dass die Anmeldeseite oder eine 404-Seite angezeigt wurde.[!UICONTROL Admin]
* **ACSD-62118** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, dass die Tabelle `sales_order_tax_item` nicht vollständig aktualisiert wurde, wenn [!DNL B2B] Bestellungen mit der Bestellmethode aufgegeben wurden.
* **ACSD-63067** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass alle Produktmengen falsch hervorgehoben sind und die Meldung *[!DNL Please specify the quantity of product(s).]* für alle Produkte in einem gruppierten Produkt angezeigt wird, wenn nur eine Menge falsch ist.
* **ACSD-63090** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Warenkorbartikel entfernt wurden, wenn ein Produkt gelöscht wurde, nachdem es zum Warenkorb hinzugefügt wurde.
* **ACSD-63182** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem beim Speichern eines doppelten Bundles mit **[!DNL MSI]** *aktiviertem* ein Fehler auftritt.
* **ACSD-63283** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, bei dem das Bestellen von Artikeln aus der Geschenkregistrierung zu einer Ausnahme führt und bei dem Geschenkregistrierungs-Aktualisierungen Elemente enthalten, die nicht zur Registrierung gehören.
* **ACSD-63299** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass der Sonderpreis für ein konfigurierbares Produkt nicht in der Storefront angezeigt wird.
* **ACSD-63325** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem beim Senden einer leeren [!DNL GraphQL]-Anfrage ein `Syntax Error: Unexpected <EOF>`-Fehler auftritt.
* **ACSD-63329** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass die Standardwerte für Attribute mit **[!UICONTROL Date]** oder **[!UICONTROL Date and Time]** Eingabetypen beim Erstellen von Produkten über die [!DNL REST API] nicht festgelegt wurden.
* **ACSD-63572** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.8) - Behebt das Problem, dass die temporären `CatalogRule` Indexertabellen nicht bereinigt werden, wenn der Indexerprozess beendet wird.
* **ACSD-63578** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass durch Klicken auf die Schaltfläche **[!UICONTROL Delete]** in **[!UICONTROL Add to Order by SKU]** in [!UICONTROL Admin] das [!DNL SKU] nicht entfernt wurde.
* Aktualisierte Versionen: **MDVA-39305-V3**
* Ersetzte Patches: **ACSD-56280**
* Veraltete Patches: **ACSD-62872**

## v1.1.57 {#v1-1-57}

* **ACSD-57570** (für Adobe Commerce >=2.4.4 &lt;2.4.4-p10) - Es wird das Problem behoben, dass ein Admin-Benutzer mit eingeschränktem Zugriff auf einen bestimmten Store nicht immer alle freigegebenen Kataloge sehen kann, denen die Produkte zugewiesen sind, noch Kunden sehen kann, die nicht gespeichert werden können, was zu Inkonsistenzen im System führt.
* **ACSD-58325** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Behebt das Problem, dass die Schaltfläche **[!UICONTROL Import]** auch nach einem Validierungsfehler verfügbar ist.
* **ACSD-59083** (für Adobe Commerce >=2.4.4 &lt;2.5.0) - Behebt das Problem, dass einige Datenbankaktualisierungsvorgänge zu einem *Fehler „Basistabelle“ oder „Ansicht nicht gefunden“ führen*, wenn das [!DNL mview]-Update gleichzeitig ausgeführt wird.
* **ACSD-61622** (für Adobe Commerce und Magento Open Source >=2.4.6-p1 &lt;2.4.7) - Es wurde das Problem behoben, dass in der Antwort [!DNL FedEx] die kontospezifischen Raten fehlen.
* **ACSD-61895** (für Adobe Commerce >=2.4.4 &lt;2.5.0) - Es wird das Problem behoben, dass die Abfrage „categories [!DNL GraphQL]&quot; Kategorien mit der Berechtigung **Zulassen** zurückgibt, selbst wenn die Stammkategorie nicht über die Berechtigung **Zulassen** verfügt.
* **ACSD-62212** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.5.0) - Es wurde das Problem behoben, bei dem der E-Mail-Inhalt für **Kennwort vergessen** nicht in die Sprache der Store-Ansicht übersetzt wurde.
* **ACSD-62481** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.5.0) - Behebt das Problem, dass der Warenkorb des Kunden leer wird, selbst wenn **[!UICONTROL Persistence]** aktiviert ist.
* **ACSD-62629** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.5.0) - Es wird das Problem behoben, bei dem eine in **[!UICONTROL Widgets]** verwendete Produktliste die Kategoriebedingung nicht widerspiegelt.
* **ACSD-62635** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.5.0) - Es wurde das Problem behoben, dass Produkte, die mit mehreren Stores zusammenhängen, in der [!DNL GraphQL] Produktabfrage nicht richtig angezeigt wurden.
* **ACSD-62671** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.5.0) - Es wird das Problem behoben, bei dem die [!DNL GraphQL]-Anfrage beim ersten Versuch keine aktuellen Adressinformationen zurückgibt.
* **ACSD-62689** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.5.0) - Es wurde das Problem behoben, dass der Kunde nach *Tiefe 4* keine Kategorien in **[!UICONTROL Related Product Rules and Widgets]** hinzufügen kann.
* **ACSD-62708** (für Adobe Commerce und Magento Open Source >=2.4.4-p11 &lt;2.4.5 || >=2.4.5-p10 &lt;2.4.6-p2 || >=2.4.6-p8 &lt;2.4.7-p1) - Behebt das Problem, dass [!DNL TinyMCE] 7-Editor-Schriftgröße in der Admin *PT* und nicht *PX* anzeigt. Jetzt können Sie die Schriftgröße auch in *PX* anstelle von *PT* festlegen.
* **ACSD-62758** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.5.0) - Behebt das Problem, dass Produktvideos auf der Detailseite von **[!UICONTROL Configurable Product]** nicht korrekt gerendert werden, wenn [!DNL URL] ausgewählte Optionen enthält.
* **ACSD-62951** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.5.0) - Es wurde das Problem behoben, bei dem die E-Mail mit der Gutschrift gesendet wurde, ohne Elemente und Gesamtwerte einzubeziehen.
* **ACSD-62965** (für Adobe Commerce >=2.4.7 &lt;2.5.0) - Es wurde das Problem behoben, dass eine `LocalizedException`-Nachricht nicht in der Antwort zur Bestellplatzierung [!DNL GraphQL] enthalten war.
* **ACSD-63286** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass Produkte, die über [!DNL API] einem freigegebenen Katalog zugewiesen sind, erst dann in der Storefront angezeigt werden, wenn eine manuelle Neuindizierung ausgeführt wird.
* **ACSD-63326** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.5.0) - Es wurde das Problem behoben, dass der [!UICONTROL Admin] nach einer Bestellung über das Backend auf eine fehlerhafte Seite umgeleitet wird.
* Aktualisierte Versionen: **ACSD-51739**
* Ersetzte Patches: **MDVA-43451**, **ACSD-62755**

## v1.1.56 {#v1-1-56}

* **ACSD-63244** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem ein [!DNL JavaScript] Fehler [!DNL Google Maps] daran hinderte, korrekt zu rendern. Es wurde das Problem behoben, bei dem es viele *nicht erfasste TypeError: this._each ist keine Funktion*-Fehler in der Konsole im [!UICONTROL Admin]-Bedienfeld.
* **ACSD-63242** (für Adobe Commerce und Magento Open Source >=2.4.6-p8 &lt;2.4.7 || >=2.4.7-p3 &lt;2.4.8) - Behebt das Problem der verlangsamten Importe beim Hinzufügen von Katalogprodukten mit mehr als 10.000 Einträgen.
* **ACSD-63062** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem falsche Warenkorbabzinsberechnungen auftreten, wenn mehrere überlappende Regeln angewendet werden.
* **ACSD-62979** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde ein Problem behoben, bei dem die Verwendung der falschen [!UICONTROL Store ID] in der [!DNL GraphQL]-Kopfzeile einen schwerwiegenden Speicherfehler verursachte.
* **ACSD-62971** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde ein Problem behoben, bei dem der Import von Lagerquellen mit nicht numerischen Werten in der Spalte **quantity** dazu führte, dass die **quantity** auf *0* gesetzt wurde.
* **ACSD-62872** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem der eindeutigen Attributvalidierung, bei der Zeitplanaktualisierungen falsch validiert werden.
* **ACSD-62755** (für Adobe Commerce und Magento Open Source >=2.4.4-p11 &lt;2.4.5 || >=2.4.5-p10 &lt;2.4.6 || >=2.4.6-p8 &lt;2.4.7 || >=2.4.7-p3 &lt;2.4.8) - Behebt das Problem, bei dem [!DNL TinyMCE] 7 Schriftgröße und Schriftart in den Editor-Initialisierungseinstellungen speziell hinzugefügt werden müssen.
* **ACSD-62670** (für Adobe Commerce und Magento Open Source >=2.4.4-p11 &lt;2.4.5 || >=2.4.5-p10 &lt;2.4.6 || >=2.4.6-p8 &lt;2.4.7 || >=2.4.7-p3 &lt;2.4.8) - Es wurde das Problem behoben, bei dem der Export von [!UICONTROL Products Ordered] Berichten nach [!DNL CSV] und [!DNL XML] einen Fehler zurückgibt.
* **ACSD-62577** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem der langsamen Leistung von Storefront-Suchanfragen, indem sowohl Abfrage- als auch Tabellenindizes optimiert werden.
* **ACSD-62475** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, bei dem die [!UICONTROL Gift Card] Produkte falsch im Warenkorb zusammengeführt wurden.
* **ACSD-62428** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem `is_out_of_stock` im Katalogsuchindex auf einen falschen Wert eingestellt ist, wenn [!DNL SKU] nicht als durchsuchbares Attribut festgelegt ist.
* **ACSD-62355** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Verbessert die Ladezeit der konfigurierbaren Produktbearbeitungsseite, wenn das konfigurierbare Produkt auf vielen Attributen mit vielen Werten basiert.
* **ACSD-61805** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Produkte in der Storefront nicht vorrätig sind, nachdem der Auftragsstatus über den [!DNL REST API] aktualisiert wurde.
* **ACSD-60811** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass das Aktualisieren des Bestellstatus mit einem benutzerdefinierten Wert oder Kommentar nur möglich ist, wenn der aktuelle Status entweder *Verarbeitung läuft* oder *Betrug* ist.
* **ACSD-62952** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass das [!UICONTROL Gift Registry]-Datum in der Storefront falsch angezeigt wird.
* **ACSD-55339** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass ein Produkt [!DNL SKU], das mit „0“ (null) beginnt, die „0“ entfernt, sodass das Angebot nicht aktualisiert werden konnte.
* Aktualisierte Patches: **ACSD-59514**
* Aktualisierte Versionen: **ACSD-60816**
* Ersetzte Patches: **ACSD-59967**

## v1.1.55 {#v1-1-55}

* **ACSD-58383** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass bei der Ausgabe einer Rückerstattung über die [!DNL REST API] mit zwei identischen Anfragen, die gleichzeitig ausgeführt werden, doppelte Gutschriften erstellt wurden.
* **ACSD-58471** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, dass dynamischer Inhalt nicht auf der Produktdetailseite geladen werden kann, wenn die zugehörigen Katalogpreisregeln geplant wurden.
* **ACSD-58566** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, bei dem [!DNL GraphQL] bei der Abfrage des Felds `created_at` in der `addPurchaseOrderComment`-Mutation einen internen Server-Fehler zurückgibt.
* **ACSD-58685** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass Verkaufs-E-Mails, die initiiert wurden, während die E-Mail-Kommunikation deaktiviert war, weiterhin gesendet wurden, sobald die E-Mail-Kommunikation wieder aktiviert wurde.
* **ACSD-58735** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass ein Admin mit eingeschränktem Administratorzugriff die abgebrochenen Warenkörbe auf der Kundenkontoseite in der [!UICONTROL Admin] für eine zugehörige Website nicht anzeigen konnte.
* **ACSD-58828** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, dass die Adresse der Server-seitigen Validierungsmeldung *erforderlich ist* angezeigt wird, wenn ein erforderliches Feld leer bleibt, zusammen mit der Client-seitigen Validierungsmeldung. Die Server-seitige Validierung zeigt die Meldung für leere erforderliche Felder nicht an, und die Client-seitige Validierung verarbeitet die Fehlerbenachrichtigung mit dem Hinweis: *Dies ist ein erforderliches Feld.*
* **ACSD-60344** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass doppelte Auftragsbestätigungs-E-Mails gesendet wurden, wenn eine **[!UICONTROL Purchase Order]** mit automatischer Genehmigung verwendet wurde.
* **ACSD-61348** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass Wunschlistenelemente in einer Umgebung mit mehreren Websites über [!DNL GraphQL], aber nicht in der Storefront sichtbar sind.
* **ACSD-61534** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass die Design-Konfiguration nicht mit dem Befehl `bin/magento config:set` festgelegt werden konnte und gesperrte Werte durch Formularbearbeitung geändert werden konnten. Jetzt gesperrte Werte, die von [!DNL CLI] mit `--lock-env` oder `--lock-conf` festgelegt wurden, können nicht aktualisiert werden.
* **ACSD-61785** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass das Aktualisieren des Attributs `reward_warning_notification` nicht über [!DNL GraphQL]-Mutation und [!DNL REST API]-Aufrufe möglich war, wodurch sein Verhalten an `reward_update_notification` angepasst wurde.
* **ACSD-62591** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, dass das Design nicht richtig wechselt, wenn die **[!UICONTROL User Agent Rules]** konfiguriert sind.
* **ACSD-62793** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem `datetime` -Attribute in exportierten Daten die Zeitkomponente nicht enthalten. Wenn **[!UICONTROL Fields Enclosure]** *aktiviert* ist, werden Attributwerte in der Spalte `additional_attributes` außerdem in doppelte Anführungszeichen gesetzt.
* **ACSD-62332** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass die Abfrage für die Produktliste [!DNL GraphQL] auf `total_count` von 10.000 Produkten beschränkt war. Es wurde das Problem behoben, bei dem [!DNL Live Search] bei der Abfrage über [!DNL GraphQL] die aktuelle Seite in den Suchkriterien auf *1* statt auf Seite *2* festlegt.
* Aktualisierte Versionen: **ACSD-46581**, **ACSD-49513**, **ACSD-52801**, **ACSD-59514**
* Ersetzte Patches: **ACSD-52801**, **ACSD-55100**
* Veraltete Patches: **ACSD-52085**, **ACSD-57854**

## v1.1.54 {#v1-1-54}

* **AC-13283** (für Adobe Commerce und Magento Open Source 2.4.6-p8) - Setzt rückwärts inkompatible Änderungen zurück, die in 2.4.6-p8 enthalten sind.
* **ACSD-60267** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass die feste Produktsteuer (FPT) korrekt angewendet wird, wenn einfache Produkte mit FPT direkt zum Warenkorb hinzugefügt werden, aber bei der Auswahl dieser Produkte über konfigurierbare Produktoptionen fehlschlägt.
* **ACSD-61103** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Fehleranzahl in der Tabelle `customer_entity` nicht auf Null zurückgesetzt wird, nachdem sich ein Kunde erfolgreich über API-Endpunkte angemeldet hat.
* **ACSD-61134** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die Zahlungsmethode [!DNL Braintree Vault] im Checkout-Workflow automatisch deaktiviert wird, wenn ein Käufer seine Rechnungsadresse aktualisiert, indem er das Kontrollkästchen *[!UICONTROL My billing and shipping address are the same]* deaktiviert.
* **ACSD-61199** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, dass die Registerkarte &quot;CMS-Seitenhierarchie“ beim Bearbeiten einer CMS-Seite mit einer bestehenden Hierarchie keine ordnungsgemäße Baumstruktur anzeigt.
* **ACSD-61200** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass in den Berechnungen für *[!UICONTROL Total Amount]* und *[!UICONTROL Total Amount Actual]* im Vertrieb die *[!UICONTROL Discount Tax Compensation Amount]* und *[!UICONTROL Shipping Discount Tax Compensation Amount]* fehlen, was zu Diskrepanzen in den Kundenauftragsdaten führt.
* **ACSD-61522** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem es möglich war, E-Mail-Adressen in die Felder *[!UICONTROL First Name]* und *[!UICONTROL Last Name]* des Gastkunden einzugeben und ungültige E-Mails zur Bestellbestätigung zu senden.
* **ACSD-61756** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Verbessert die Leistung von `AdvancedSalesRule` Filtern.
* **ACSD-61799** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Behebt das Problem, dass der Gesamtrabatt falsch berechnet wird, wenn mehrere Warenkorbregeln mit festen Rabatten auf das Angebot angewendet werden.
* **ACSD-61845** (für Adobe Commerce und Magento Open Source >=2.4.7-p1 &lt;2.4.8) - Behebt den Fehler, der auftritt, wenn eine Anfrage nur mit der Accept-Kopfzeile *text/html* gesendet wird.
* **ACSD-62056** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass das Hochladen von Bildern für ein konfigurierbares Produkt fehlschlägt, wenn MSI installiert ist.
* **ACSD-62485** (für Adobe Commerce >=2.4.4 &lt;2.4.6-p8 || >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass `async.operations.all` Consumer beim Erstellen eines Unternehmens nicht mehr funktioniert.
* Aktualisierte Versionen: **ACSD-48661**, **ACSD-55100**, **ACSD-61553**
* Veraltete Patches: **ACSD-51846**

## v1.1.53 {#v1-1-53}

* **ACSD-48318** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die Verschachtelung der Umgebungsemulation nicht zulässig ist. Die Emulation beginnt nun während des Aufrufs `send()`, sobald die Emulation während des Aufrufs `getInfoBlockHtml()` beendet wird.
* **ACSD-59930** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Verbessert die Leistung der Flüsse **[!UICONTROL Create]**, **[!UICONTROL Save]** und **[!UICONTROL Delete]** des Unternehmens.
* **ACSD-60584** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Zugriffstoken, das für den Benutzer auf einer Website erstellt wurde, auf Kundeninformationen auf anderen Websites zugreifen oder diese ändern darf.
* **ACSD-60804** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, dass das Bearbeiten eines Kunden, der mit einer gelöschten Firma verknüpft ist, den Fehler *Aufruf einer Memberfunktion `getSuperUserId()` auf null* verursacht.
* **ACSD-61133** (für Adobe Commerce >=2.4.4-p5 &lt;2.4.5 || >=2.4.5-p4 &lt;2.4.6 || >=2.4.6-p2 &lt;2.4.8) - Es wurde das Problem behoben, bei dem `sales_clean_quotes` [!DNL cron] Angebote aus nicht genehmigten Bestellungen löscht.
* **ACSD-61528** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wird das Problem behoben, bei dem das Abrufen von Rollen aus dem [!UICONTROL Admin] mit [!DNL GraphQL] keine Ergebnisse zurückgibt.
* **ACSD-61553** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem **[!UICONTROL Cart Price Rule]** Rabatte falsch berechnet wurden, wenn mehrere Rabatte mit unterschiedlichen Prioritäten und **[!UICONTROL Maximum Qty Discount is Applied To]** auf das Produkt angewendet wurden.
* **ACSD-61667** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Verbessert die Inventarleistung bei der Versanderstellung im Falle vieler Bezugsquellen mit Abholung im Geschäft.
* **ACSD-61969** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem Benutzende einen Gutscheincode eingeben müssen, bei dem die Groß-/Kleinschreibung beachtet wird und der genau mit dem Gutscheincode übereinstimmt, der konfiguriert wurde.
* Aktualisierte Versionen: **ACSD-54989**, **ACSD-60632**

## v1.1.52 {#v1-1-52}

* **BUNDLE-3375** (für Adobe Commerce und Magento Open Source) - Fügt alle erforderlichen Felder hinzu, um die Anforderungen des 3DS-VISA-Mandats zu erfüllen, wenn [!DNL Braintree] als Zahlungs-Gateway verwendet wird.
* **ACSD-59366** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wird das Problem behoben, bei dem ein Fehler auftritt, wenn versucht wird, ein Team zu löschen, das deaktivierte Benutzende enthält, die nicht in der Teamliste sichtbar sind.
* **ACSD-59865** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Behebt das Problem, dass ein [!UICONTROL Cart Price Rule] zuvor angewendete Regeln nicht aufhebt, wenn die Menge des Produkts im Warenkorb nicht ausreicht, um die Regeln anzuwenden.
* **ACSD-59925** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem beim Sortieren von Elementen in der [!UICONTROL Media Gallery] nach Position in GraphQL.
* **ACSD-59952** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wird das Problem behoben, bei dem beim Erstellen einer [!UICONTROL Shared Catalog] mit einer Gruppen-ID, die einer vorhandenen [!UICONTROL Shared Catalog] zugewiesen ist, ein Fehler auftritt.
* **ACSD-60590** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Verbessert die Leistung der Generierung von [!UICONTROL Bestsellers Aggregated Daily Reports] für eine große Anzahl von aufgegebenen Bestellungen.
* **ACSD-60673** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass die [!UICONTROL Cart Price Rule] für mehrere Zahlungsmethoden an der Kasse nicht angemessen auf die spezifische Zahlungsmethode angewendet wird.
* **ACSD-60684** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Sortierung von GraphQL-Produkten nach mehreren Feldern nicht wie erwartet funktioniert.
* **ACSD-60788** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, dass benutzerdefinierte Skripte für [!DNL Google Tag Manager] aufgrund von CSP-Fehlern (Content Security Policy) nicht ausgeführt werden.
* **ACSD-61322** (für Adobe Commerce >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, bei dem [!UICONTROL Products/Categories], die den [!UICONTROL Shared Catalog] für die Standardgruppe nicht zugewiesen waren, weiterhin in der XML-Sitemap enthalten sind.
* **ACSD-61366** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass der Befehl `setup:static-content:deploy --jobs 4` mit mehreren fehlgeschlagenen Aufträgen ausgeführt wird und der Fehler *Port muss innerhalb des Host-Parameters* konfiguriert werden, wenn der Port für die DB-Verbindung angegeben wird.
* Aktualisierte Patches: ACSD-51857, ACSD-57394

## v1.1.51 {#v1-1-51}

* **ACSD-59786** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.8) - Es wurde das Problem behoben, bei dem GraphQL beim Abrufen einer Angebots-ID für ein abgelaufenes Angebot einen internen Server-Fehler zurückgibt.
* **ACSD-60234** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Behebt das Problem, dass am [!DNL PayPal] ein falscher Betrag angezeigt wird, wenn der Rabatt von der Zahlungsmethode angewendet wird.
* **ACSD-59967** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7-p2) - Es wurde das Problem behoben, bei dem ein JavaScript-Fehler das korrekte Rendern von [!DNL Google Maps] verhinderte.
* **ACSD-60326** (für Adobe Commerce >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, bei dem in der GraphQL-Abfrage für den Kundenrückgabestatus ein Fehler auftrat.
* **ACSD-60538** (für Adobe Commerce >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, dass, wenn ein Produkt in *[!UICONTROL All Store Views]* deaktiviert und nur in bestimmten Bereichen der Store-Ansicht aktiviert ist, die Produktattribute in der GraphQL-Antwort nicht korrekt angezeigt werden, was dazu führt, dass das Produkt nicht richtig angezeigt wird.
* **ACSD-60631** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem GraphQL einen Fehler zurückgibt, wenn dasselbe einfache Produkt mehreren konfigurierbaren Produkten zugewiesen wird.
* **ACSD-60632** (für Adobe Commerce und Magento Open Source >=2.4.5-p8 &lt;2.4.8) - Es wird das Problem behoben, dass bei jedem Versuch einer Auftragserteilung eine neue Adresse gespeichert wird, unabhängig davon, ob die Bestellung erfolgreich erstellt wurde oder nicht.
* **ACSD-60816** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass die vom APM-Agenten injizierten [!DNL New Relic Browser Monitoring] -Skripte nicht mit CSP (Content Security Policy) konform sind und ihre Ausführung verhindern.
* **ACSD-61195** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wurde das Problem behoben, dass auf der letzten Seite keine Artikel im Warenkorb für die GraphQL-Warenkorbanfrage zurückgegeben wurden.
* Aktualisierte Patches: ACSD-59378

## v1.1.50 {#v1-1-50}

* **ACSD-59280** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Behebt den Fehler *Aufruf der undefinierten Methode ReflectionUnionType::getName()*, der bei der Installation der 2.4.4-pX-Versionen auftritt.
* **ACSD-45049** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.4-p8 || >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, dass eine Attributeinstellung von Customer *[!UICONTROL Is required]* gemäß dem Website-Umfang in Admin nicht ordnungsgemäß funktioniert.
* **ACSD-46938** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Behebt das Problem mit der Performance der DB Trigger-Neuerstellung während `setup:upgrade`.
* **ACSD-48210** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wird das Problem behoben, bei dem durch die Aktualisierung eines *[!UICONTROL Website Scope]*-Attributs in einer bestimmten Store-Ansicht die Attributwerte im globalen Umfang überschrieben werden.
* **ACSD-54887** (für Adobe Commerce und Magento Open Source >=2.4.4-p4 &lt;2.4.4-p9 || >=2.4.5-p3 &lt;2.4.5-p8 || >=2.4.6-p1 &lt;2.4.6-p6) - Behebt das Problem, dass der Warenkorb des Kunden nach Ablauf der Kundensitzung mit aktiviertem [!UICONTROL Persistent Shopping Cart] gelöscht wird.
* **ACSD-58141** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Es wurde das Problem behoben, dass PHPSESSID bei POST-Anfragen im Bereich der Storefront für einen angemeldeten Kunden neu generiert, wenn der [!DNL L2 Redis cache] aktiviert ist und der Kunde von „Admin“ aktualisiert wurde.
* **ACSD-58352** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Es wird das Problem behoben, bei dem Rückgabeattributbeschriftungen für die Standardspeicheransicht über die GraphQL-API zurückgegeben werden, wenn in der Anfragekopfzeile eine nicht standardmäßige Speicheransicht angegeben ist.
* **ACSD-58442** (für Adobe Commerce >=2.4.4 &lt;2.4.7-p1) - Es wurde das Problem behoben, dass Geräte mit einer Breite von 768 Pixel als Mobilgeräte behandelt wurden, wodurch das Menü und die Kopfzeile in einer Mobilansicht anstelle eines Desktops geladen wurden.
* **ACSD-58790** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.8) - Repariert Pinch-to-Zoom-Funktionen auf den Produktdetailseiten-Bildern in der Mobilansicht auf [!DNL Chrome].
* **ACSD-59036** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Behebt eine Ausnahme, die beim Laden von Produktpreisen mit unteren und oberen Grenzen gleich $0 auftritt.
* **ACSD-59229** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass aufgrund des alten Wertes der Anfrage „X-Magento-Vary“ Informationen zu Kundengruppen im falschen Segment gespeichert wurden.
* **ACSD-59378** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, bei dem URL-Neuschreibungen auf Store-Ebene beim Import fälschlicherweise aktualisiert wurden.
* **ACSD-59514** (für Adobe Commerce >=2.4.4 &lt;2.4.7-p2) - Es wurde das Problem behoben, dass Formulare im Admin-Bereich mit [!DNL Page Builder] den Fehler *[!DNL Page Builder]5 Sekunden lang gerendert haben, ohne Sperren freizugeben.* nach dem Absenden des Formulars in der Browser-Konsole und Änderungen können nicht gespeichert werden.
* **ACSD-60303** (für Adobe Commerce >=2.4.4-p9 &lt;2.4.5 || >=2.4.5-p8 &lt;2.4.6 || >=2.4.6-p6 &lt;2.4.8) - Es wurde das Problem behoben, dass keine Bestellung von Admin aufgegeben werden kann, wenn die HTML-Minimierung aktiviert ist.
* **ACSD-60441** (für Adobe Commerce und Magento Open Source 2.4.4-p9 || 2.4.5-p8 || 2.4.6-p6 || 2.4.7-p1) - Behebt das Problem beim Aktualisieren von Kunden über den Endpunkt `V1/customers` [!DNL REST API] bei Verwendung des vom Backend generierten Integrations-Zugriffstokens.
* Aktualisierte Patches: ACSD-57003

## v1.1.49 {#v1-1-49}

* **ACSD-56979** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass Produktbilder nach dem Löschen eines Staging-Updates entfernt wurden.
* **ACSD-57086** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass Bestellungen, die von nicht standardmäßigen Websites mit aktivierten Nutzungsbedingungen aufgegeben wurden, nicht korrekt verarbeitet wurden.
* **ACSD-57588** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass beim Versand einer Bestellung an mehrere Adressen bei der Verarbeitung der Regions-ID ein Fehler auftrat.
* **ACSD-57643** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass Produkte mit benutzerdefinierten Optionen fälschlicherweise über GraphQL zum Warenkorb hinzugefügt wurden.
* **ACSD-57846** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass GraphQL-Produkte, die mit einem Filter nach Nullpreisen suchen, aufgrund einer Ausnahme keine Ergebnisse zurückgeben.
* **ACSD-57941** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem Produktoptionen fälschlicherweise dem Admin Store anstatt den jeweiligen Stores zugewiesen werden.
* **ACSD-58375** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, bei dem die falsche *[!DNL YouTube API Key]*-Konfiguration beim Hinzufügen eines [!DNL YouTube]-Videos auf Store-Ansichtsebene einen Fehler verursacht.
* **ACSD-58739** (für Adobe Commerce und Magento Open Source >=2.4.7 &lt;2.4.8) - Es wird das Problem behoben, bei dem eine partielle Neuindizierung einen Fehler auslöst.
* **ACSD-58446** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass beim Löschen eines Teams mit untergeordneten Benutzenden oder Teams unabhängig von deren Status (inaktiv) das System eine informative Fehlermeldung bereitstellt, die nicht mit der Benutzeroberfläche übereinstimmt.
* **ACSD-58054** (für Adobe Commerce >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass es möglich ist, Kunden-Token für inaktive Kunden über die API zu generieren.
* **ACSD-58163** (für Adobe Commerce >=2.4.3 &lt;2.4.7) - Behebt das Problem, dass ein *[!UICONTROL Cart Price Rule]* für einen Gastkunden keinen Rabatt aus dem entsprechenden *[!UICONTROL Customer Segment]* Warenkorb ohne Couponcode anwendet.
* **ACSD-57045** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass URL-Neuschreibungen zu unendlicher Seitenschleife führen, nachdem *[!UICONTROL Website Root]* in *[!UICONTROL Hierarchy]* deaktiviert wurde.
* Aktualisierte Patches: ACSD-46815, ACSD-47027, ACSD-51683, ACSD-55031, ACSD-51819, ACSD-54965-v2

## v1.1.48 {#v1-1-48}

* **ACSD-55566** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wird das Problem behoben, bei dem die `mergeCart`-Mutation mit einem &quot;*Internen Serverfehler*&quot; in der [!DNL GraphQL]-Antwort fehlschlägt, wenn Quell- und Zielkarten zusammengeführt werden, die dieselben Bundle-Elemente enthalten.
* **ACSD-56546** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, bei dem konfigurierbare und gebündelte Produkte in der Storefront als **Nicht vorrätig** angezeigt wurden, wenn die **Anzeige der Produktkonfiguration** *deaktiviert* ist.
* **ACSD-56635** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass der importierte Kunde mit derselben E-Mail-Adresse dupliziert wird, wenn ein Import verwendet wird, bei dem die Kontofreigabe **auf *Global* gesetzt ist.**
* **ACSD-56741** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Fehlermeldung &quot;*Versuch, auf Array-Offset mit dem Wert vom Typ null* zuzugreifen“, die während `setup:upgrade` angezeigt wird, wenn die Datenbank einen benutzerdefinierten [!DNL MySQL]-Trigger enthält, der nicht mit dem Indexierungsmechanismus und [!DNL MView] in Zusammenhang steht, wird jetzt behoben.
* **ACSD-57315** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem, wenn in [!DNL PayPal Payflow Pro] jedes Mal, wenn auf die Schaltfläche [!UICONTROL Fetch] im Bildschirm **[!UICONTROL View transaction]** in Admin geklickt wird, eine neue Transaktion erstellt wird.
* **ACSD-57337** (für Adobe Commerce >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass ein Admin-Benutzer mit Zugriffsbeschränkungen auf bestimmte Websites Unternehmen von allen Websites im Raster **[!UICONTROL Companies]** sehen kann.
* **ACSD-57394** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Behebt das Problem der falschen Produktsortierung nach mehreren Sortierfeldern in [!DNL GraphQL].
* **ACSD-57565** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem im **[!UICONTROL Order]**-Dashboard falsche Bestellinformationen angezeigt werden, bis der Zeitraum aktualisiert wird. Das Dashboard zeigt jetzt die richtigen Bestellstatistiken beim ersten Laden an.
* **ACSD-57854** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass [!DNL GraphQL]-Anfragen des Produkts deaktivierte Kategorien in den Kategorieaggregationen zurückgaben.
* **ACSD-58008** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem durch die Aktualisierung eines geplanten Updates die vorherige Version eines Staging-Elements entfernt wurde, wenn kein Enddatum angegeben war.
* Aktualisierte Patches: MDVA-39305-V2, ACSD-48627, ACSD-54965

## v1.1.47 {#v1-1-47}

* **ACSD-55241** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Attribute *[!UICONTROL Used]* und *[!UICONTROL Times Used]* falsche Werte für generierte Coupons anzeigen, wenn sie beim Auschecken mit mehreren Adressen verwendet werden.
* **ACSD-56760** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Admin-Benutzer, der auf eine bestimmte Website beschränkt ist, keine neuen Produkte innerhalb einer Kategorie sortieren oder hinzufügen kann, falls der Webstore eine eigene Stammkategorie hat.
* **ACSD-56858** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, bei dem B2B-Unternehmensrollenberechtigungen für einen eingeschränkten Unternehmensadministrator falsch angezeigt werden.
* **ACSD-57074** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, bei dem das benutzerdefinierte *Ja/Nein*-Attribut mit `attrbute_code`, das mit `price_` beginnt, nicht ordnungsgemäß mit der Indizierung funktioniert und Produkte mit solchen Attributen am Frontend nicht verfügbar sind.
* Aktualisierte Patches: ACSD-53378, ACSD-51819

## v1.1.46 {#v1-1-46}

* **ACSD-46767** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wird das Problem behoben, dass die Kategorieseiten-Caches ungültig werden, wenn sich die Lagermenge ändert, auch wenn das Produkt noch auf Lager ist.
* **ACSD-54656** (für Adobe Commerce >=2.4.5 &lt;2.4.6) - Behebt das Problem, dass das unsichtbare reCAPTCHA beim Auschecken fehlschlägt, was verhindert, dass eine Bestellung aufgegeben wird.
* **ACSD-55100** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass GraphQL in den Suchergebnissen nicht mehr als 10.000 Produkte zurückgibt.
* **ACSD-56621** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass der aktualisierte Vor- und Nachname im Abschnitt Grußkopfzeile für den Benutzer „Unternehmensadmin“ nicht angezeigt wurde.
* **ACSD-56842** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem, dass die verzögerten Proxys und die verzögerten Proxy-Factories nach der Ausführung von `setup:di:compile` fehlen.
* **ACSD-57003** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Behebt das Problem, dass der Bestellstatus in *[!UICONTROL Complete]* geändert wird, anstatt in *[!UICONTROL Processing]*, wenn eine Bestellung teilweise zurückerstattet und teilweise versendet wird.
* Aktualisierte Patches: ACSD-50260-v2, ACSD-54966

## v1.1.45 {#v1-1-45}

* **ACSD-56886** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, dass ein konfigurierbares Produkt nicht mehr auf Lager ist, wenn eines von zwei untergeordneten Produkten durch ein geplantes Update deaktiviert wird.
* **ACSD-56616** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wird das Problem behoben, dass gebündelte Produkte in der Storefront als vorrätig angezeigt werden, wenn ihre einfachen Produkte nicht vorrätig sind.
* **ACSD-56515** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Administrator mit Berechtigungen auf Website-Ebene keinen dynamischen Block hinzufügen oder bearbeiten kann.
* **ACSD-56447** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, bei dem das Hinzufügen desselben Produkts zum Warenkorb über parallele REST-Web-API-Anfragen zu zwei separaten Artikeln im Warenkorb führt.
* **ACSD-56415** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Behebt das Problem, dass die Performance der partiellen Preisindizierung aufgrund einer `DELETE`-Abfrage verlangsamt wird, wenn die Datenbank viele partielle Preisdaten zum Indizieren hat.
* **ACSD-54965** (für Adobe Commerce >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, dass im Visual Merchandising-Raster nicht der richtige Bestand angezeigt wird, wenn ein Produkt nur einem benutzerdefinierten Bestand zugewiesen wird.
* **ACSD-52824** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Schaltflächen PayPal Express, Google Pay und Apple Pay für Firmenkunden angezeigt werden, wenn solche Zahlungsmethoden in den Unternehmenseinstellungen deaktiviert sind.
* Aktualisierte Patches: ACSD-56193

## v1.1.44 {#v1-1-44}

* **ACSD-56790** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass Benutzende beim Sortieren von Kategorieprodukten mit der Option **Von Lager nach unten** zum Admin-Dashboard weitergeleitet werden, und der Fehler `Invalid security or form key. Please refresh the page` wird oben auf dem Bildschirm angezeigt.
* **ACSD-56280** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Bestellung von Elementen aus einer Geschenkregistrierung zu einer Ausnahme führt.
* **ACSD-56246** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, bei dem Daten aus dem benutzerdefinierten Mehrfachauswahlattribut entfernt werden, wenn ein geplantes Update für ein Produkt aktiv wird.
* **ACSD-56193** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4) - Es wurde das Problem behoben, dass der Varnish/Fastly-Cache nicht aktualisiert wurde, wenn ein geplanter Block in der Kategoriebeschreibung mit Page Builder verwendet wurde.
* **ACSD-56158** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Abfrage „Warenkorb“ den Gesamtsteuerwert für jede Steuerregel zurückgibt.
* **ACSD-56023** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass Widget-Inhalte auf der CMS-Seite nicht aktualisiert werden, wenn der Cache aktiviert ist.
* **ACSD-55427** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass Admin-Benutzende die Zuweisung eines Produkts zu einem freigegebenen Katalog auf der Produktseite in Admin nicht aufheben können.
* **ACSD-55352** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, dass nach dem Erstellen einer partiellen Gutschrift mit Belohnungspunkten für Kunden der Bestellstatus zu „Geschlossen“ wechselt und die Optionen für Gutschriften von der Admin-Bestellseite verschwinden.
* **ACSD-55231** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass Produkte nicht über die Schnellbestellungsfunktion zum Warenkorb hinzugefügt werden können.
* **ACSD-54283** (für Adobe Commerce >=2.4.3 &lt;2.4.4) - Es wurde das Problem behoben, dass Produkte/Kategorien, die nicht dem freigegebenen Katalog für die Standardkategorie (allgemeine Gruppe) zugewiesen waren, weiterhin in der XML-Sitemap enthalten waren.
* Aktualisierte Patches: ACSD-52041, ACSD-54040, ACSD-51819

## v1.1.43 {#v1-1-43}

* **ACSD-54972** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass die kanonische Kategorie-URL nach dem Ändern der Kategorie-URL nicht aktualisiert wurde.
* **ACSD-53636** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5) - Behebt das Problem, dass der reguläre Preis auf Produktlistenseiten für konfigurierbare Produkte mit untergeordneten Produkten mit Sonderpreisen nicht angezeigt wird.
* **ACSD-54885** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem beim Auschecken mehrerer Adressen, wenn der Admin-Benutzer die Funktion *Als Kunde anmelden* verwendet.
* **ACSD-55610** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass eine teilweise stornierte Bestellung einen falschen Rabattbetrag aufweist.
* **ACSD-55334** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Korrigiert Übersetzungen für Beschriftungen durch Übersetzungswörterbücher in der GraphQL-Antwort.
* **ACSD-54739** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass die Bedingung für den Lagerstatus eines Produkts für zugehörige Produktregeln nicht angewendet wurde.
* **ACSD-53925** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass der Administrator den CMS-Block mit dem Produktkarussell nicht speichern konnte, wenn der `catalog_product_price` Dimensionsmodus auf *Website* festgelegt war.
* **ACSD-52714** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass der Datumsfilter im Admin-Raster nicht funktioniert, wenn das Datumsformat auf *Y-m-d* festgelegt ist.
* **ACSD-55055** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Verbessert die Leistung beim Laden von Produktattributen in Warenkorbpreisregeln im Warenkorb.
* **ACSD-53790** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass mehrere RMAs für ein einzelnes Produkt über die REST-API erstellt werden können.
* **ACSD-56090** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5) - Es wird das Problem behoben, dass die GraphQL-Anfrage mit den Daten aller Stores und nicht mit den spezifisch angeforderten Store-Daten antwortet.
* **ACSD-54983** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass das Abrufen der UID des Firmenbenutzers mit der GraphQL-Anfrage nicht möglich ist, wenn der Benutzerstatus auf *[!UICONTROL Inactive]* festgelegt ist.
* **ACSD-53309** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass bei der Kennzeichnung *[!UICONTROL Regular Price]* keine Steuer vollständig angewendet wurde, wenn die anpassbare Option ausgewählt wurde.
* **ACSD-55305** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass das *[!UICONTROL Edit Company User]*-Popup auf der Seite **[!UICONTROL myAccount]** > **[!UICONTROL Company Structure]** mit einem Lader auf dem Bildschirm einfriert.
* Aktualisierte Patches: ACSD-49013

## v1.1.42 {#v1-1-42}

* **ACSD-53658** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, bei dem *[!UICONTROL Recently Viewed]* Produktdaten in der Store-Ansicht nicht ordnungsgemäß aktualisiert wurden.
* **ACSD-54626** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass keine neue Bestellregel (&lt;ph ID=&#39;119&#39;/>) mit dem Attribut `NUMBER_OF_SKUS` über [!DNL GraphQL] erstellt werden kann.`createPurchaseOrderApprovalRule`
* **ACSD-53845** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt das [!DNL MySQL] Verbindungs-Timeout-Problem, wenn `consumer max_messages` = 0 ist.
* **ACSD-54890** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wird das Problem behoben, bei dem `aggregate_sales_report_bestsellers_data` [!DNL MySQL] Fehler verursacht, da `/tmp` der Datenträger nicht genügend Speicherplatz hat.
* **ACSD-55112** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass die Schaltfläche *[!UICONTROL Submit review]* mehrmals ohne [!DNL Google reCAPTCHA v3]-Validierung angeklickt werden kann.
* **ACSD-54264** (für Adobe Commerce >=2.4.4-p5 &lt;2.4.5 || >=2.4.5-p4 &lt;2.4.6 || >=2.4.6-p2 &lt;2.4.7) - Behebt das Problem, dass die Fehlermeldung *„Das angeforderte Attribut kann nicht aktualisiert werden. Zeilenkennung: store_id“* erscheint, wenn ein Kunde versucht, mit einem verhandelbaren Angebot aus einer anderen Shop-Ansicht auszuchecken.
* **ACSD-54418** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, bei dem ein fester Rabattbetrag fälschlicherweise auf jedes untergeordnete Produkt des dynamisch preispflichtigen Pakets angewendet wurde.
* **ACSD-55238** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Fehlerbehebungen beim Speichern des leeren Produkts *[!UICONTROL Meta Description]*.
* **ACSD-54966** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Gutscheincode mit einer eingeschränkten Nutzung pro Kunde nicht wiederverwendet werden kann, wenn die vorherige Bestellung fehlgeschlagen ist.
* **ACSD-54060** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wird das Problem behoben, dass ein Admin mit Zugriffsbeschränkung ein Produkt nicht speichern kann, wenn es sich um ein untergeordnetes Produkt eines anderen Produkts handelt, das einem anderen Umfang zugewiesen wurde.
* **ACSD-48910** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wurde ein Problem behoben, bei dem ein Bündelprodukt, das mehreren Bezugsquellen zugewiesen ist, nach der Fakturierung und dem Versand einer Bestellung nicht mehr vorrätig ist, selbst wenn es noch eine Menge ungleich null aufweist.
* **ACSD-55381** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Behebt einen internen Server-Fehler bei der Abfrage der Felder `configurable_product_option_uid` und `configurable_product_option_value_uid` von einem [!DNL B2B] *[!UICONTROL Requisition list]* über [!DNL GraphQL].
* **ACSD-55628** (für Adobe Commerce >=2.4.4-p2 &lt; 2.4.5 || >=2.4.5-p1 &lt; 2.4.6) - Fehlerbehebungen beim Hochladen einer Datei im Unternehmensregistrierungsformular und beim Ersetzen einer Datei durch ein Kundenattribut in der Storefront.
* Aktualisierte Patches: ACSD-51240, ACSD-51890, ACSD-53098

## v1.1.41 {#v1-1-41}

* **ACSD-54376** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Behebt das Problem, das im Warenkorb auftritt, wenn ein Produkt aus dem freigegebenen Katalog entfernt wird, nachdem es bereits zum Warenkorb hinzugefügt wurde.
* **ACSD-53722** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass sich der Preis für gebündelte Produktoptionen auf $0 ändert, wenn geplante Updates für verschiedene Bereiche aktiv werden.
* **ACSD-53643** (für Adobe Commerce >=2.4.3 &lt;2.4.7) - Behebt das Problem, dass die Bestellung eine falsche Summe aufweist, wenn eine Bestellung mit deaktivierten oder nicht vorrätigen Produkten aufgegeben wird. Dies wird behoben, indem die Schaltfläche *[!UICONTROL Place Order]* für solche Bestellungen ausgeblendet wird.
* **ACSD-54067** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt das Problem, dass ein Produktvideo nicht auf einem Mobilgerät wiedergegeben wird.
* **ACSD-55414** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Verbessert die Leistung, wenn MariaDB versucht, die EAV-entity_id von der Zeichenfolge in eine Ganzzahl umzuwandeln.
* **ACSD-51819** (für Adobe Commerce >=2.4.4 &lt;2.4.4-p4) - Es wurde das Problem behoben, dass mehrere Bestellungen mit derselben Angebots-ID aufgegeben werden können.
* **ACSD-53118** (für Adobe Commerce >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass der *[!UICONTROL Cart Price Rule]* mit Couponcode angewendet wird, während das Produkt ein leeres -Attribut aufweist, was hätte zur Invalidierung der Regel führen müssen.
* **ACSD-54324** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass die Anfrage &quot;GraphQL-Anforderungslisten“ die Paginierungseinstellungen nicht berücksichtigt und alle Ergebnisse zurückgibt.
* Aktualisierte Patches: MDVA-42855-v2

## v1.1.40 {#v1-1-40}

* **ACSD-54680** (für Adobe Commerce >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass es nicht möglich ist, ein B2B-Angebot zu verarbeiten, das für ein Produkt mit mehreren zugewiesenen Quellen eingereicht wurde.
* **ACSD-54040** (für Adobe Commerce >=2.4.4-p5 &lt;2.4.5 || >=2.4.5-p4 &lt;2.4.6) - Behebt das Problem, dass das Feld *[!UICONTROL Created]* bei aktivierten B2B-Modulen in der Reihenfolge Details leer ist.
* **ACSD-54319** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Behebt das Problem, dass der Produktpreis im Bericht *[!UICONTROL Product in Cart]* den Wert Null aufweist.
* **ACSD-53378** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Verbessert die Ladezeit der Kaufbestätigungsseite für Kunden mit großen Adressbüchern.
* **ACSD-52657** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass das Minicart im sekundären StoreReview, der eine Subdomain verwendet, nicht aktualisiert wurde.
* **ACSD-53414** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Benutzer mit eingeschränktem Administratorzugriff CMS-Seiten außerhalb seines Berechtigungsbereichs sehen kann.
* **ACSD-54472** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass sich Kunden eines abgelehnten Unternehmens weiterhin authentifizieren können und Kunden eines blockierten und eines abgelehnten Unternehmens weiterhin Bestellungen aufgeben können. Der Patch fügt zusätzliche Validierungen für GraphQL-Endpunkte hinzu.
* **ACSD-52801** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Fügt die Option für eine teilweise Übereinstimmung bei der Suche nach Produkten in GraphQL hinzu.
* **ACSD-55004** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass der Validator beim Hochladen einer Importdatei, die größer als der in `php.ini` konfigurierte Wert ist, abstürzte.
* **ACSD-54989** (für Adobe Commerce >=2.4.4-p5 &lt;2.4.5 || >=2.4.5-p4 &lt;2.4.6 || >=2.4.6-p2 &lt;2.4.7) - Behebt das Problem, dass ein Unternehmensadministrator keine Bestellung aufgeben kann, wenn *[!UICONTROL Enable Purchase Orders]* auf *[!UICONTROL Yes]* und *[!UICONTROL Purchase Order]* auf *[!UICONTROL No]* gesetzt ist.
* **ACSD-54007** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt den Fehler *„Undefinierter Array-Schlüssel „_scope“* beim Importieren von Kundendaten.
* **ACSD-55031** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Behebt den *Typ „Mixed“ kann nicht null sein* Fehler während der Kompilierung.
* **ACSD-54961** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass ein eingeschränkter Admin-Benutzer den *Produktüberprüfungsstatus* nicht massenweise aktualisieren kann.
* **ACSD-55256** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass nur das erste Bild erfolgreich im Bildregler angezeigt wurde.
* Aktualisierte Patches: ACSD-52041, ACSD-54106

## v1.1.39 {#v1-1-39}

* **ACSD-53704** (für Adobe Commerce >=2.4.0 &lt;2.4.7) - Es wird das Problem behoben, bei dem der Belohnungspunktverlauf nach Ablauf der Belohnungspunkte falsch berechnet wird.
* **ACSD-53583** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Verbessert die partielle Neuindizierungsleistung für *Produktkategorien* und *Produktkategorien*-Indexer.
* **ACSD-54026** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Behebt eine falsche Fehlermeldung für eine `updateCompanyRole` GraphQL-Anfrage für einen nicht autorisierten Benutzer.
* **ACSD-54106** (für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5) - Es wurde das Problem behoben, bei dem die Sortierung von Kategorieprodukten nach Namen für Zeichen mit türkischem Akzent falsch ist.
* **ACSD-52219** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass in Admin Grids gespeicherte Filter nicht wie erwartet funktionieren, wenn häufig zwischen Lesezeichenansichten gewechselt wird.
* **ACSD-54342** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt eine falsche Fehlermeldung *Fehler in der Datenstruktur: Beim Importieren einer CSV-Datei ohne gültige Daten werden die Werte gemischt*.
* **ACSD-54660** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde ein neues Eingabeattribut *sort* hinzugefügt, um Kundenaufträge in GraphQL nach `sort_field` und `sort_direction` zu sortieren.
* **ACSD-54776** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wird das Problem behoben, dass nicht aktivierte *[!UICONTROL Use Default Value]* und nicht standardmäßige Produktfeldwerte für die zweite Website-, Store- und Store-Ansicht nicht gespeichert werden.
* **ACSD-53998** (für Adobe Commerce und Magento Open Source >=2.4.4-p2 &lt;2.4.5 || >=2.4.5-p1 &lt;2.4.7) - Behebt das Problem, dass ein **[!UICONTROL Dynamic Block]** basierend auf einem **[!UICONTROL Customer Segment]** nach der Abmeldung von einem Kundenkonto nicht ordnungsgemäß funktioniert.
* **ACSD-53204** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Fehlerbehebungen *Das Produkt kann nicht gespeichert werden.* Fehler bei gleichzeitigen Anfragen zum Hinzufügen von Bildern zur Produktgalerie mithilfe des Endpunkts `rest/V1/products/<sku>/media`.
* **ACSD-47657** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde ein Zwischenspeicherungsmechanismus für AWS-Anmeldeinformationen hinzugefügt. Ein Anmeldedaten-Anbieter verwendet jetzt den Magento-Cache, um die von AWS für die EC2-Konfiguration abgerufenen Anmeldedaten zwischenzuspeichern.
* Aktualisierte Patches: ACSD-51984, ACSD-51574.

## v1.1.38 {#v1-1-38}

* **ACSD-53098** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4) - Es wird das Problem behoben, dass Produkte, die einem freigegebenen Katalog zugewiesen sind, nicht in der Storefront angezeigt werden, wenn ein partieller Index ausgeführt wird.
* **ACSD-54018** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Behebt Leistungsprobleme mit dem [!UICONTROL Product List]-Widget, das in der Widget-Bedingung ein nicht-globales Attribut verwendet.
* **ACSD-54111** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Behebt das Problem, dass die Produktminiaturbilder nicht in der Storefront angezeigt werden, wenn das Seitenverhältnis des Wasserzeichenbildes nicht mit dem Produktbild übereinstimmt.
* **ACSD-47669** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Fehlerbehebungen *Integritätsbeschränkungsverletzung: 1452 Untergeordnete Zeile kann nicht hinzugefügt oder aktualisiert werden: Eine Fremdschlüssel-Begrenzung schlägt fehl* Fehler beim Importieren von CSV-Produkten.
* **ACSD-53347** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass die Ausführung des Preisindexers zu viel Zeit in Anspruch nimmt.
* **ACSD-52287** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Behebt das Problem mit dem falschen Bestellstatus im archivierten Bestellraster, wenn die asynchrone Rasterindizierung aktiviert ist.
* **ACSD-52929** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Behebt das Problem mit redundanten Anfragen zur Neuindizierung von standardmäßigen Quellelementen, wenn der Inventarindexer im asynchronen Modus konfiguriert ist.
* **ACSD-53824** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass der `UpdateMultiselectAttributesBackendTypes` Migrationsdaten-Patch das Größenlimit für Datenbanktransaktionen während `setup:upgrade` überschreitet.

## v1.1.37 {#v1-1-37}

* **ACSD-52613** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wird das Problem behoben, dass Caches und Indizes aktualisiert werden, selbst wenn von der REST-API keine Aktualisierungen an `Inventory_source` Elementen vorgenommen werden.
* **ACSD-51884** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, bei dem der Cache-Pfad für das Produktbild nach Ausführung des Befehls zur Größenanpassung falsch wird.
* **ACSD-53628** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, bei dem im CSV-Kundenauftragsbericht falsche Sonderzeichen angezeigt wurden.
* **ACSD-53148** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, bei dem zwei parallele Anfragen in GraphQL zum Hinzufügen desselben konfigurierbaren Produkts zum Warenkorb dazu führten, dass sich zwei separate Artikel im Warenkorb mit derselben Produkt-SKU befanden.
* **ACSD-52606** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt das Problem, dass die Fehlermeldung *Ihre Bestellung ist nicht abholbereit* angezeigt wird, wenn der Benutzer auf **[!UICONTROL Notify Order is Ready for Pickup]** klickt.
* **ACSD-51574** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem, dass das Bild im Frontend nicht aktualisiert wird, nachdem es durch ein anderes Bild mit demselben Namen ersetzt wurde.
* **ACSD-53728** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass die Fertigstellung des EAV-Indexers des Produkts länger dauert.
* **ACSD-53979** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Behebt das JS-Problem, das auf der Homepage auftritt, wenn die Begrüßungsnachricht ein einfaches Anführungszeichen enthält.
* **ACSD-52085** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass ein konfigurierbares Produkt mit einem Sonderpreis nicht im Karussell des Produkts sichtbar war.
* **ACSD-53795** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem mit dem ungültigen Datentyp im `indexer_update_all_views` Cron-Auftrag.
* **ACSD-52143** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, bei dem benutzerdefinierte Optionen nach dem Produktimport entfernt wurden.
* **ACSD-53750** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Behebt den *Rohrbruch- oder Verbindungsfehler* bei der Neuindizierung von `catalog_product_price` mit mehreren Threads.
* **ACSD-49843** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.0 || >=2.4.1 &lt;2.4.7) - Behebt das Problem, dass der Link beim Produktdownload nicht verfügbar ist, nachdem der bestellte Artikel mit der Online-Zahlungsmethode automatisch fakturiert wurde, wobei die Einstellung **[!UICONTROL Payment Action]** = **[!UICONTROL Sale]** aktiviert ist.
* **ACSD-47054** (für Adobe Commerce >=2.4.2 &lt;2.4.6) - Es wurde das Problem behoben, dass bei der Vorschau-Neuindizierung eine Neuindizierung für alle Stores ausgeführt wurde, was zu Langsamkeit führte.
* Es wurden neue Versionen für ACSD-46541, ACSD-47079 hinzugefügt.
* ACSD-49970-v3 durch ACSD-54095 ersetzt.

## v1.1.36 {#v1-1-36}

* **ACSD-53239** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt; 2.4.6) - Es wurde das Problem behoben, dass der Inventar-Indexer im Zeitplanmodus alle Caches bereinigt.
* **ACSD-50887** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Produktattribut-Eigenschaft *[!UICONTROL Use in Search Results Layered Navigation]* auf *Ja* festgelegt werden kann, ohne dass die Option *[!UICONTROL Use in search]* auf *Ja* gesetzt ist.
* **ACSD-51846** (für Adobe Commerce und Magento Open Source >=2.4.3-p2 &lt;2.4.6) - Behebt das *Interne Fehler*, das auftritt, weil nicht alle Ebenen der REST-API-Payload validiert werden.
* **ACSD-52906** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass das X-Magento-Vary-Cookie für angemeldete Kunden, die zum selben Kundensegment gehören, falsch gesetzt wurde, was bei einigen Seiten zu einer fehlerhaften Zwischenspeicherung führte.
* **ACSD-52736** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, dass eine *Warenkorbpreisregel*, die Anforderungen an die konfigurierbare Produktmenge enthält, nicht wie erwartet funktioniert.
* **ACSD-47875** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Admin-Benutzende ein Produkt nicht aus dem Admin-Bereich zu einem Kundenwagen hinzufügen können, um einen bestimmten Bereich für die Store-Ansicht bei der Bestandsverwaltung anzuzeigen.
* **ACSD-53176** (für Adobe Commerce >=2.3.7 &lt;2.4.5) - Es wurde das Problem behoben, bei dem *Zugehörige Produktregel* mit *eine der* Bedingungen ist, die nicht mit Produkten übereinstimmen.
* **ACSD-51666** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Behebt den Fehler *Die Sitzung ist abgelaufen. Bitte erneut anmelden.* Dies geschieht, nachdem ein Kunde versucht, sich anzumelden.
* Es wurden neue Versionen für MDVA-39305-v2 hinzugefügt.
* Die Anforderungen für ACSD-19640 wurden aktualisiert.

## v1.1.35 {#v1-1-35}

* **ACSD-51899** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die standardmäßige Versandadresse im Checkout-Versandschritt automatisch mit einer zuvor ausgewählten Abholadresse in der Filiale ausgefüllt wird.
* **ACSD-52041** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Fehlermeldung *[FEHLER] [!DNL Page Builder] 5 Sekunden lang gerendert wurde, ohne Sperren freizugeben.* Wird im Chrome-Browser angezeigt, wenn der mit [!DNL Page Builder] bearbeitete Inhalt gespeichert wird.
* **ACSD-52095** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, bei dem der Wert `manage_stock` in der CSV-Datei nach dem Produktexport fälschlicherweise auf 0 gesetzt wurde.
* **ACSD-51358** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wird das Problem behoben, bei dem das Entfernen eines geplanten Updates ohne Enddatum dazu führt, dass andere geplante Updates für dieselbe Entität entfernt werden.
* **ACSD-48070** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass beim Bearbeiten eines geplanten Updates ein Trigger aufgetreten ist.
* **ACSD-51890** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Schaltfläche [!UICONTROL Submit review] mehrmals ohne [!DNL Google reCAPTCHA] v3-Validierung angeklickt werden kann.
* **ACSD-51984** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass nicht aktivierte *[!UICONTROL Use Default Value]*- und *[!UICONTROL non-default product field]*-Werte für die zweite Website-, Store- und Store-Ansicht nicht gespeichert wurden.
* **ACSD-52398** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Behebt den Fehler *Die angeforderte Menge ist nicht verfügbar*, der beim Versuch auftritt, die Menge eines gebündelten Produkts im Warenkorb in der Storefront zu aktualisieren.
* **ACSD-52786** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wird das Problem behoben, bei dem eine Katalogregelbedingung *SKU* für alle Produkte gilt, die mit der angegebenen SKU beginnen.
* **ACSD-52921** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wird das Problem behoben, bei dem ein interner Fehler auftritt, wenn Warenkorbdetails von GraphQL angefordert werden, wenn ein nicht vorrätiges konfigurierbares Produkt im Warenkorb vorhanden ist.
* **ACSD-51683** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass eine anpassbare Option nicht mit GraphQL zum Warenkorb hinzugefügt werden kann.
* **ACSD-52133** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Kundenkonto nach einem Upgrade nicht gespeichert werden kann.
* **ACSD-52202** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Behebt das Problem, dass sich die verkaufsfähige Menge des Standardaktienbestands fälschlicherweise auf 0 ändert, wenn ein nicht standardmäßiger Bestand bei der Auftragserfüllung auf 0 Menge geändert wird.
* **ACSD-51265** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem mit `catalog_product_price` Neuindizierungsleistung, wenn das System zu viele gebündelte Produkte enthält.
* **ACSD-52831** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Kunden keine verhandelbaren Angebotsbestellungen aufgeben können, wenn [!DNL Google reCAPTCHA v3 Invisible] aktiviert ist.
* **ACSD-51845** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, dass nachfolgende Produkte mit Stufenpreisen und verschiedenen Attributsätzen nicht über die asynchrone Massen-REST-API aktualisiert werden können.
* **ACSD-52815** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass die Eingabe für das Mengenfeld einer nicht standardmäßigen Quelle nur bis zu 6 Stellen unterstützt, im Gegensatz zu 8 für einen Standardbestand.
* **ACSD-51149** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass der geplante ImportExport mit aktivierten Katalogberechtigungen Indexer ungültig macht und dann Cron-basierte Cache-Leerungen zwischenspeichert.
* **ACSD-50815** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, dass eine Dezimalmenge für ein einfaches Produkt nicht für eine neue gebündelte Produktoption verwendet werden kann.
* Aktualisierte Versionen für ACSD-47803.
* Titel für ACSD-51892 aktualisiert.
* Aktualisierung von ACSD-51379.
* Aktualisierung von ACSD-49970-v2.

## v1.1.34 {#v1-1-34}

* **ACSD-52277** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Admin-Benutzer nach Auswahl einer Store-Ansicht beim Erstellen einer neuen Bestellung in Admin nicht ordnungsgemäß umgeleitet wird.
* **ACSD-50813** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass der Administrator nicht in der Lage war, gebündelte Produkte mit einem Schrägstrich in der SKU mit der Funktion [!UICONTROL Add Products by SKU] zur Admin-Bestellung hinzuzufügen.
* **ACSD-51630** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass das Herunterladen von Administratorseiten durch eine große Anzahl von Systemmeldungen verlangsamt wurde.
* **ACSD-51853** (für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.7) - Es wurde das Problem behoben, dass kopierte Textstile bei Verwendung des [!UICONTROL Page Builder] nicht angewendet wurden.
* **ACSD-52160** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wurde das Problem behoben, bei dem das Produktvalidierungsergebnis für die Warenkorbpreisregel basierend auf der Regelbedingung „Wenn ein Artikel im Warenkorb GEFUNDEN/NICHT GEFUNDEN wurde, obwohl alle/eine dieser Bedingungen erfüllt ist“ nicht ordnungsgemäß bewertet wurde.
* **ACSD-51636** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass der Unternehmensadministrator bzw. die Unternehmensadministratorin keine neuen Benutzenden aus dem Abschnitt Kundenkonto hinzufügen kann, obwohl er bzw. sie über alle erforderlichen Rollen und Berechtigungen verfügt.
* **ACSD-51739** (für Adobe Commerce >=2.4.6 &lt;2.4.7) - Behebt das Problem, dass ein Fehler zurückgegeben wird, wenn die `structure_id` in einer CompanyTeam GraphQL-Anfrage angefordert wird.
* **ACSD-51857** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die langsame Leistung des `aggregate_sales_report_bestsellers_data` Cron-Berichts zu großen Sales_Order- und `sales_order_item`-Datenbanktabellen auf die Art und Weise zurückzuführen war, wie die Hauptdatenabfrage geschrieben wurde.
* **ACSD-48448** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Behebt das Problem, dass während der Auftragsstornierungen ein Race-Condition-Problem auftritt, das zu einem doppelten Eintrag in der Tabelle `inventory_reservation` führt.
* **ACSD-52689** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.6) - Es wurde das Problem behoben, dass Bilder nicht mit der REST-API in den Amazon S3-Speicher hochgeladen werden können.
* **B2B-2674** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Fügen Sie der GraphQL-Abfrage 1customAttributeMetadata1 eine Caching-Funktion hinzu.
* Es wurden neue Versionen für ACSD-44938 hinzugefügt.
* Es wurden Anforderungen für ACSD-46988 hinzugefügt.

## v1.1.33 {#v1-1-33}

* **ACSD-50478** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.5) - Korrigiert den Datenbankrollback-Befehl für einen Fall, in dem der DB-Dump Trigger und einen *SQL-Trennzeichen*-Befehl enthält.
* **ACSD-50512** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Behebt den *Fehler: Der herunterladbare Link ist nicht mit dem Produkt verbunden. Überprüfen Sie den Link und versuchen Sie es erneut.* Fehler, der beim Aktualisieren des Startdatums für ein herunterladbares Produkt-Staging-Update auftritt.
* **ACSD-50949** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass der Preisfilter in der erweiterten Suche keine ordnungsgemäßen Ergebnisse zurückgibt, wenn er zusammen mit dem SKU-Filter verwendet wird.
* **ACSD-51645** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Behebt den Fehler, der beim Speichern einer neuen Warenkorb-Preisregel ausgelöst wird, wenn die Erweiterung `Magento_OfflineShipping` deaktiviert ist.
* **ACSD-50895** (für Adobe Commerce >=2.4.5 &lt;2.4.7) - Behebt das Problem, dass [!DNL Google Analytics] 3 GTM-Tags nicht ausgelöst werden, wenn [!DNL Google Analytics] 4 GTM nicht konfiguriert ist.
* **ACSD-51102** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wird das Problem behoben, dass eine Katalogregel, die auf eine große Anzahl von Produkten angewendet wird, nicht korrekt indiziert wird, wenn die Regel durch ein geplantes Update aktiviert wird.
* **ACSD-50368** (für Adobe Commerce und Magento Open Source >= 2.4.3 &lt;2.4.5) - Es wird das Problem behoben, dass die `group_id` der Kundin oder des Kunden ignoriert wird, wenn eine Kundin oder ein Kunde über die Async REST-API oder die Async Bulk REST-API erstellt wird.
* **ACSD-51497** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.0 || >= 2.4.1 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Kunde eine Katalogseite nicht nach benutzerdefiniertem Attribut des Dropdown-Typs sortieren kann.
* **ACSD-51408** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt; 2.4.7) - Es wurde das Problem behoben, bei dem der Bestellartikelstatus fälschlicherweise auf *[!UICONTROL Backordered]* gesetzt wurde.
* **ACSD-51735** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Es wurde das Problem behoben, bei dem der Bestellartikelstatus fälschlicherweise auf *[!UICONTROL Ordered]* gesetzt wurde, wenn der Produktbestand *0* ist.
* **ACSD-51792** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Behebt das Problem, dass eine Seite nicht das Impression-Ereignis hat, wenn [!DNL Google Tag Manager] 4 aktiviert ist.
* **ACSD-51471** (für Adobe Commerce >=2.4.3 &lt;2.4.7) - Es wird das Problem behoben, dass ein Admin-Benutzer ein geplantes Update für ein gebündeltes Produkt, das ein einfaches Produkt verwendet, das selbst ein geplantes Update aufweist, nicht speichern kann.
* **ACSD-51700** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Behebt den Fehler, der beim Wechseln der Store-Ansichten auf einer herunterladbaren Produktbearbeitungsseite in Admin passiert.
* **ACSD-51120** (für Adobe Commerce >=2.3.7 &lt;2.4.3) - Es wird das Problem behoben, dass der Cache für GraphQL-GET-Anfragen für CMS-Seiten mit CMS-Blöcken, die über ein Staging-Update aktualisiert werden, nicht gelöscht wird.
* **ACSD-51240** (für Adobe Commerce >=2.4.4 &lt;2.4.6) - Behebt das Problem, dass die hochgeladene Datei fehlt, wenn die Registrierung über das Unternehmensregistrierungsformular erfolgt.
* **ACSD-51907** (für Adobe Commerce >=2.4.2 &lt;2.4.3) - Es wurde das Problem behoben, dass ein Benutzer mit eingeschränktem Administratorzugriff keine Gutschrift mit einer Offline-Rückerstattung erstellen kann.
* **ACSD-52148** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4) - Es wurde das Problem behoben, bei dem die [!DNL Google V3 reCAPTCHA] Admin-Anmeldung gelegentlich fehlschlug.
* **ACSD-51431** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, dass ein Indexerstatus *funktioniert*, auch wenn im Änderungsprotokoll keine neuen Einträge vorhanden sind.
* **ACSD-51892** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Behebt das Leistungsproblem, bei dem Konfigurationsdateien mehrmals geladen werden.
* Veraltete ACSD-51114.

## v1.1.32 {#v1-1-32}

* **ACSD-49628** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die [!UICONTROL Page Builder's] mehrfachen Fehler verhinderten, dass der Administrator ein Produkt ohne Inhaltsberechtigungen speichern konnte.
* **ACSD-51305** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass nicht vorrätige konfigurierbare untergeordnete Produkte in der GraphQL-Antwort nicht verfügbar sind.
* **ACSD-50621** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, dass [!UICONTROL Tier Prices] für verschiedene Websites im freigegebenen Katalog nicht angezeigt werden, wenn versucht wird, sie in einer Umgebung mit mehreren Websites zu bearbeiten.
* **ACSD-51041** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.0 || >=2.4.1 &lt;2.4.6) - Verbessert die Leistung des Preisindexers.
* **ACSD-51379** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Änderungen am Seitentext-Inhalt über [!UICONTROL Page Builder] nicht gespeichert wurden.
* **ACSD-49480** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass nur eine Warenkorbpreisregel auf den Warenkorb angewendet wurde.
* **ACSD-51230** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass das Geschenkkartenkonto gelöscht wird, wenn eine teilweise Rückerstattung eines einfachen Produkts aus einer Bestellung verarbeitet wurde.
* **ACSD-51238** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Inventarquelle entfernt wird, wenn konfigurierbare Produkte aktualisiert und der Preis bearbeitet wird.
* **ACSD-50794** (für Adobe Commerce >=2.4.1 &lt;2.4.7) - Es wird das Problem behoben, bei dem die Details zur Geschenknachricht oder Geschenkverpackung in der Datenbank nicht aktualisiert werden, wenn sie über GraphQL entfernt wird.
* **ACSD-51528** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass die Spalte *x_forwarded_for* in der Tabelle *sales_order* Nullwerte enthält.
* **ACSD-50849** (für Adobe Commerce >=2.4.4 &lt;2.4.6) - Es wird das Problem behoben, dass das Hinzufügen eines neuen Produkts zur Kategorie nach dem Löschen des Caches dazu führt, dass die Positionen und Auswahlen der vorhandenen Produkte nicht übereinstimmen.
* **ACSD-51294** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem GTM/GA-Preis, -Menge, -Steuer, -Versand und -Umsatz als Zeichenfolge an [!DNL Google Analytics] und GTM gesendet wurden.
* **ACSD-51204** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass ein vollständig verkauftes Produkt nach dem Erstellen einer Gutschrift nicht wieder auf Lager ist.
* **ACSD-51291** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.4-p4 || >=2.4.5 &lt;2.4.5-p3) - Es wurde das Problem behoben, durch das Administratoren mit eingeschränktem Zugriff auf eine Website dem Produkt Bilder/Videos hinzufügen können, die mehreren Websites zugewiesen wurden.
* Es wurden neue Versionen für ACSD-50336 hinzugefügt.
* Patches von ACSD-49970 ersetzt.

## v1.1.31 {#v1-1-31}

* **ACSD-50345** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4 || >=2.4.4-p1 &lt;2.4.6) - Behebt das Problem, dass reCAPTCHA v2 nach dem Übermitteln einer fehlgeschlagenen Zahlung nicht neu geladen wird.
* **ACSD-50817** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Optimiert den Cron-Auftrag `sales_clean_quotes` für eine schnellere Ausführung.
* **ACSD-49392** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.0 || >= 2.4.1 &lt;2.4.7) - Es wurde das Problem behoben, bei dem sich der Bestellstatus nach einer teilweisen Rückerstattung für ein gebündeltes Produkt in „Geschlossen“ ändert.
* **ACSD-51036** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Es wird das Problem behoben, bei dem die Race-Bedingungen während gleichzeitiger REST-API-Aufrufe zu einer Überschreibungen der Versandstatusinformationen in der Tabelle [!UICONTROL Items Ordered] führen.
* **ACSD-50858** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Verbessert die Leistung beim Laden des Bannerinhalts.
* Es wurden neue Versionen für MDVA-39305-v2, ACSD-45169 hinzugefügt.
* Die Patches ACSD-50260-v2 wurden aktualisiert.

## v1.1.30 {#v1-1-30}

* **ACSD-50336** (für Adobe Commerce und Magento Open Source >=2.4.4-p1 &lt;2.4.4-p3) - Es wurde das Problem behoben, dass keine E-Mails zu Produktalarmen gesendet werden, wenn ein Produkt wieder auf Lager ist oder der Preis geändert wird.
* **ACSD-50367** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass der Export von Kundenadressen nicht funktioniert, wenn ein Attribut für eine Kundenadresse mit mehreren Auswahlen ohne Werte erstellt wurde.
* **ACSD-49877** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Behebt das Problem, dass die automatische Videowiedergabe auf Mobilgeräten nicht funktioniert [!DNL Safari], wenn das Video direkt mit einer Remote-Videodatei und nicht mit einem Streaming-Service verknüpft ist.
* **ACSD-50165** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Fehlerbehebung *Die Datei kann nicht gelöscht werden. Warnung!Verknüpfung aufheben: Keine solche Datei oder derartiges Verzeichnis* beim Leeren des JS/CSS-Cache vom Administrator.
* **ACSD-49737** (für Adobe Commerce und Magento Open Source >=2.4.1-p1 &lt;2.4.7) - Es wurde das Problem behoben, bei dem ein Coupon nach einer fehlgeschlagenen Kartenzahlung fälschlicherweise als verwendet markiert wurde.
* **ACSD-50814** (für Adobe Commerce und Magento Open Source >=2.4.6 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Administrator bzw. eine Administratorin keine Gutschrift erstellen konnte.
* **ACSD-50116** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass ein Admin-Benutzer keine URL-Umschreibung für Unterkategorien der Ebene 3 oder darunter erstellen konnte.
* **ACSD-49513** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5) - Behebt das Problem, dass die Remote-Speichersynchronisierung aufgrund von 0-Byte-Dateien fehlschlägt.
* **ACSD-46683** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, bei dem der Versandpreis *Noch nicht berechnet anzeigt*.
* **ACSD-49129** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Es wurde das Problem behoben, bei dem das *[!UICONTROL content]*-Attribut (base64-Bildcode) in `rest/V1/products/sku/media` Produktmedien-API-Antworten nicht zurückgegeben wurde.
* **ACSD-50276** (für Adobe Commerce >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass das Kundenregistrierungsformular in der Storefront nicht funktioniert, wenn ein Kundenattribut mit mehreren Auswahlen erstellt wurde.
* **ACSD-50527** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Behebt den Fehler, der beim Speichern einer Seite mit einem leeren dynamischen Block auftritt.
* **ACSD-49973** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Verbessert die Leistung beim Abrufen von gebündelten Produkten über GraphQL.
* **ACSD-51114** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wird das Problem behoben, dass ein zufälliges Produkt aus großen Katalogen verschwindet, wenn die asynchrone Indizierung aktiviert ist. Verbessert die Leistung der asynchronen Neuindizierung für große Kataloge.
* **B2B-2598** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.7) - Fügen Sie den Abfragen [!UICONTROL availableStores], [!UICONTROL countries], [!UICONTROL country], [!UICONTROL currency] und [!UICONTROL storeConfig] GraphQL eine Caching-Funktion hinzu.
* Es wurden neue Versionen für MDVA-42806, ACSD-48627, ACSD-46815 hinzugefügt.
* Die Patch-Metadaten für ACSD-49773, ACSD-47179, ACSD-48300 wurden aktualisiert.

## v1.1.29 {#v1-1-29}

* **ACSD-49389** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.7) - Es wurde das Problem behoben, dass eine Abholbereitschafts-E-Mail von der API gesendet wurde, wenn die Bestellung nicht zur Abholung bereit ist.
* **ACSD-49822** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Aktualisierungen auf der Seite [!UICONTROL Requisition List] nicht auf [!UICONTROL Print Requisition List] angezeigt wurden.
* **ACSD-48771** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem beim Aktualisieren des Inhaltsbausteins des Spaltenblocks von älteren [!DNL Page Builder] Versionen behoben.
* **ACSD-49464** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, dass Rechnungen, Sendungen und Gutschriften nicht aus dem Archiv zurückverschoben werden, wenn die orderId unterschiedlich ist.
* **ACSD-49773** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Es wurde das Problem behoben, dass der Produktexport fehlschlug, wenn AWS S3 als Remote-Speicher verwendet wird.
* **ACSD-49748** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass keine Einladungen gesendet werden konnten.
* **ACSD-49502** (für Adobe Commerce >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass der herunterladbare Link nach der Anwendung einer Staging-Aktualisierung auf das herunterladbare Produkt nicht ordnungsgemäß aktualisiert wurde.
* **ACSD-49527** (für Adobe Commerce >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass in Unternehmensrollen von GraphQL die Paginierung nicht korrekt angezeigt wurde.
* **ACSD-49706** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, bei dem der Standardwert für ein visuelles Musterattribut gespeichert wird, wenn kein Wert ausgewählt ist.
* **ACSD-49835** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem der Wert des Standardcheckfelds verwenden auf Store-Ebene für ein Attribut mit Mehrfachauswahl nicht korrekt gespeichert wurde.
* **ACSD-49898** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass im Produktraster eine Ausnahme ausgelöst wird, wenn ein gebündeltes Produkt einen Sonderpreis von mehr als 1.000 aufweist.
* **ACSD-50234** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.5) - Behebt das Problem mit dem falschen Kundennamen in der Bestätigungs-E-Mail bei einer Bestellung mit [!DNL PayPal].
* **ACSD-49960** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, dass das Filtern nach Datum für das Kundenauftragsraster nicht funktioniert.
* **ACSD-49849** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, bei dem die Kunden-E-Mail durch die E-Mail [!DNL PayPal] ersetzt wurde, wenn eine Bestellung über GraphQL bei [!DNL PayPal Express] aufgegeben wurde.
* **ACSD-49839** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass bei der Preisfindung und Struktur für freigegebene Kataloge in Admin ein Fehler ausgegeben wurde, wenn Produkte Einzel- oder Doppelanführungszeichen in der SKU haben.
* **ACSD-49970** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Behebt die fehlerhafte Behandlung von GraphQL-Fehlern, wenn das [!DNL New Relic] Reporting aktiviert ist.
* **ACSD-50260** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wurde das Problem behoben, bei dem GraphQL-Produktsuchergebnisse auf 10.000 Ergebnisse beschränkt waren.
* **ACSD-48813** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Behebt das Problem, dass die Suche basierend auf der Suchgewichtung der Attribute keine relevanten Ergebnisse anzeigt.

## v1.1.28 {#v1-1-28}

* **ACSD-48204** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.3) - Es wird das Problem behoben, bei dem eine auf der Grundlage des Attributs „Ja/Nein“ erstellte Katalogpreisregel den ausgewählten Bereich nicht berücksichtigt.
* **ACSD-47704** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, bei dem das gebündelte Produkt nur den Preis der vorrätigen Produkte anzeigt.
* **ACSD-49370** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, bei dem das Produktattribut *Datum/Uhrzeit* im GraphQL-Schema einen *FilterMatchTypeInput*-Typ aufweist.
* **ACSD-48807** (für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.7) - Es wurde das Problem behoben, dass Kundenproduktbewertungen nicht nach Storereview über GraphQL gefiltert wurden.
* **ACSD-49433** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, bei dem der Standardbetrag als Zwischensumme im Warenkorb für Geschenkkarten mit einem offenen Betrag angezeigt wurde.
* **ACSD-48866** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Behebt das Problem, dass beim Anfordern von RSS-Feeds für Kategorien ein Fehler auftritt.
* **ACSD-48784** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, bei dem die Segmentpreise für Kunden fälschlicherweise zwischen Kundengruppen zwischengespeichert wurden.
* **ACSD-48857** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass Benutzende nach der Bearbeitung mit Page Builder keine Änderungen speichern konnten.
* **ACSD-49065** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Angebotselemente im Admin nicht angezeigt werden, wenn sie nur dem benutzerdefinierten Lager zugewiesen waren.
* **ACSD-49179** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, bei dem im Bestellbericht falsche Beträge angezeigt wurden, wenn für verschiedene Stores unterschiedliche Währungen verwendet wurden.
* **ACSD-49286** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wird das Problem behoben, dass ein Produkt zweimal zum Warenkorb hinzugefügt wird, wenn mehrere Produkt-Widgets auf der Seite vorhanden sind.
* **ACSD-49574** (für Adobe Commerce >=2.4.4 &lt;2.4.7) - Fügt Funktionen hinzu, um Produktaktualisierungen von Geschenkgutscheinen in einem Warenkorb über GraphQL zu unterstützen.
* Aktualisierter Patch: ACSD-48694.

## v1.1.27 {#v1-1-27}

* **ACSD-48362** (für Adobe Commerce >=2.4.1 &lt;2.4.7) - Es wird das Problem behoben, bei dem bei einer Bestellung mit einem verhandelbaren Angebot die standardmäßige Versandadresse anstelle einer neuen verwendet wird.
* **ACSD-48059** (für Adobe Commerce >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass Händler &quot;[!UICONTROL Match product by rule]&quot; nicht in der Kategorie speichern konnten.
* **ACSD-48216** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.3.8 || >=2.4.0 &lt;2.4.7) - Behebt das Problem, bei dem [!UICONTROL AUTO_INCREMENT] der [!UICONTROL inventory_source_item]-Tabelle beim [!UICONTROL UPDATE]-Vorgang ansteigt.
* **ACSD-47908** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.3.8 || >=2.4.0 &lt;2.4.7) - Behebt den Fehler „Ein Wert kleiner oder gleich 0 wird erwartet“ bei der Auswahl von Herkunft und Menge im Versandschritt während des Checkouts.
* **ACSD-49497** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, dass eine Bestellung nach dem Versand im Verarbeitungsstatus verbleibt und eine teilweise Rückerstattung angewendet wird.
* **ACSD-48694** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.3.8 || >=2.4.1 &lt;2.4.7) - Behebt das Problem, bei dem der Fehler „Ungültige Statusänderung angefordert“ einen Kunden daran hindert, eine Bestellung aufzugeben.
* **ACSD-49013** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.7) - Es wurde das Problem behoben, dass E-Mail-Bestätigungen beim Erstellen von Kunden, die die Bulk-API verwenden, nicht in das Gebietsschema der Website übersetzt wurden.
* **ACSD-48164** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wurde das Problem behoben, dass ein eingeschränkter Administrator bzw. eine Administratorin einen Wert auf Website-Ebene nicht speichern konnte.
* **ACSD-48404** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4) - Es wurde das Problem behoben, bei dem „Paginierung der Kategorie speichern = Ja“ einen Fehler verursachte, wenn die Zurück-Schaltfläche des Browsers gedrückt wurde.
* **ACSD-48634** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Behebt JS-Fehler auf einer Staging-Aktualisierungsseite, wenn &quot;[!UICONTROL Google Analytics Content Experiments]&quot; aktiviert ist.
* **ACSD-49042** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Es wurde das Problem behoben, dass ein Produkt mit unendlicher Rückreihenfolge nicht über die Storefront bestellt werden kann.
* Aktualisierte Patches: ACSD-48366, ACSD-48661.

## v1.1.26 {#v1-1-26}

* **ACSD-47937** (für Adobe Commerce und Magento Open Source 2.4.4 || >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, bei dem Benachrichtigungen zu Preisnachlässen aufgrund des Caching auf Anwendungsebene nicht immer gesendet werden.
* **ACSD-48661** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, dass bei einem Kreditlimit des Unternehmens von mehr als 999 das Speichern des Unternehmens aufgrund eines Validierungsfehlers durch das Kommatrennzeichen verhindert wird.
* **ACSD-48773** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.7) - Es wurde das Problem behoben, dass die E-Mail-Vorlage für Belohnungspunkte aus dem falschen Store entnommen wurde.
* **ACSD-48587** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.7) - Es wird das Problem behoben, bei dem HTML-Sonderzeichen in den Übereinstimmungsregeln für Produkte-Widgets verhindern, dass übereinstimmende Produkte angezeigt werden.
* **ACSD-48212** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, bei dem der Produktimport das Produkt der falschen Quelle zuordnet.
* **ACSD-47988** (für Adobe Commerce und Magento Open Source >=2.3.7 &lt;2.4.6) - Es wurde das Problem behoben, dass durch den Produktexport HTML-Tags aus der Page Builder-Produktbeschreibung gekürzt wurden.
* **ACSD-48366** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass das Produktbild nicht in der E-Mail-Vorlage „Zurück zur Lager“ angezeigt wurde.
* **ACSD-48417** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.7) - Es wird das Problem behoben, bei dem ein SQL-Fehler auftritt, nachdem eine Zeitplanänderung für ein Produkt erstellt und ein anderes Produkt gespeichert wurde.

## v1.1.25 {#v1-1-25}

* **ACSD-48058** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, dass die Neuindizierung des Produktpreises nicht funktioniert, wenn das Produktpaket keiner Website zugewiesen ist.
* **ACSD-48262** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wurde das Problem behoben, dass Produkte im Frontend nicht sichtbar sind, wenn die Einstellung „Alle Produkte pro Seite zulassen“ auf „Ja“ gesetzt war.
* **ACSD-48293** (für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4) - Es wird das Problem behoben, dass die zusammengesetzten Produkte nicht mehr vorrätig sind, wenn die untergeordneten Produkte, die ausverkauft waren, wieder auf Lager sind.
* **ACSD-47520** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass Kunden bei der Erstellung einer Gutschrift Prämienpunkte verlieren.
* **ACSD-48044** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4) - Es wurde das Problem behoben, dass das Anwenden mehrerer Geschenkgutscheine auf eine Bestellung mit Mehrfachversand die Aufgabe von Bestellungen verhindert.
* **ACSD-48300** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass keine Rückgabe erstellt werden kann, wenn das konfigurierbare Produkt entfernt wurde.
* **ACSD-47910** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Behebt das Problem fehlender Bestellungen, Rechnungen, Lieferungen und Gutschriften in den entsprechenden Entitätsrastern.
* **ACSD-47292** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass nicht vorrätige gebündelte Produkte in der GraphQL-Antwort nicht verfügbar sind, wenn die Einstellung „Nicht vorrätige Produkte anzeigen“ auf „Ja“ gesetzt war.
* **ACSD-48234** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wird das Problem behoben, bei dem das Katalogsuchergebnis eine falsche Anzahl von Kategorieelementen anzeigt, wenn die Option „Nicht vorrätig anzeigen“ aktiviert ist.
* **ACSD-48313** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.5) - Es wird das Problem behoben, dass die Spalte „Configurable_variations“ nicht geparst wird, wenn der Attributwert ein Komma enthält. Derselbe Parsing-Algorithmus wird für „additional_attributes“ verwendet.
* **ACSD-48627** (für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6) - Es wird das Problem behoben, bei dem das nicht vorrätige konfigurierbare Produkt einen Fehler verursacht, wenn eine GraphQL-Anfrage gesendet wird, um Details zum Warenkorb abzurufen.
* Aktualisierter Patch: MDVA-39384.

## v1.1.24 {#v1-1-24}

* **ACSD-45168** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Es wurde das Problem behoben, dass SEO-freundliche URLs nicht für Produkte generiert wurden, deren *url_key*-Attribute auf Store-Ansichtsebene überschrieben wurden.
* **ACSD-46865** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass das Raster „Sendung“ und „Gutschrift“ nicht ausgefüllt ist, wenn die asynchrone Indizierung aktiviert ist.
* **ACSD-47004** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Es wurde das Problem behoben, dass keine MwSt. auf eine Rechnungsadresse ohne MwSt.-ID angewendet wurde.
* **ACSD-47803** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, bei dem nicht vorrätige konfigurierbare Produktmuster als verfügbar angezeigt wurden.
* **ACSD-47137** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Verbessert die Ladegeschwindigkeit der Bildergalerie, wenn der Pub/Media-Ordner sehr groß ist.
* **ACSD-46770** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass E-Mails zu Admin-Bestellungen gesendet wurden, selbst wenn die E-Mail zur *E-Mail-Bestellbestätigung* deaktiviert war.
* **ACSD-47955** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, bei dem GraphQL den Warenkorbabschlag nicht korrekt anzeigt.
* **ACSD-46617** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde ein Problem behoben, bei dem die Schaltfläche *Mit Checkout fortfahren* ausgegraut ist, selbst wenn die Zwischensumme größer ist als der konfigurierte *Mindestbestellbetrag*.
* **ACSD-47079** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5) - Es wird das Problem behoben, dass der Lagerstatus von zusammengesetzten Produkten (Bundle, Gruppiert und Konfigurierbar) nicht aktualisiert wird, wenn sich der Lagerstatus von Unterprodukten über REST-API-POST /rest/V1/inventory/source-items ändert.
* **ACSD-47336** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Fehlerbehebungen *Etwas ist schiefgelaufen.* Fehler beim Verwerfen von Benachrichtigungen in Commerce Admin.
* **ACSD-47559** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass der Bereich Vorschau der E-Mail-Vorlage nicht vollständig sichtbar war.
* **ACSD-47920** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass Bestellungen als Gastbenutzer über die REST-API auch dann aufgegeben werden können, wenn die Option *Gast-Checkout zulassen* deaktiviert ist.
* Patches ersetzt: MDVA-39305, MDVA-42855.

## v1.1.23 {#v1-1-23}

* **ACSD-47179** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass ein Administrator mit eingeschränktem Zugriff auf einen bestimmten Bereich keine Produktbewertungen löschen kann.
* **ACSD-47107** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5) - Es wurde das Problem behoben, bei dem der Rabatt für Katalogpreisregeln auf benutzerdefinierte Produktoptionen angewendet wurde.
* **ACSD-47232** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass Coupons mit Bedingungen für die Gesamtgewichtung nicht in der Admin angewendet werden können.
* **ACSD-46519** (für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.6) - Es wurde das Problem behoben, bei dem die GraphQL categoryList-Anfrage eine falsche product_count für eine Ankerkategorie zurückgibt.
* **ACSD-47027** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Behebt eine langsame UpdateCompanyRole-GraphQL-Anfrage.
* **ACSD-47666** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass die Filterfunktion im Raster Admin > System > Berechtigungen > Benutzerrollen > eine Rolle > Rollenbenutzer nicht funktioniert.
* **ACSD-47497** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass die Registerkarte Services in der Konfiguration unter dem Administrator nicht angezeigt wurde.
* Aktualisierter Patch: ACSD-47743.
* Patches ersetzt: MDVA-42807.

## v1.1.22 {#v1-1-22}

* **ACSD-47444** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.3) - Behebt den _Fehler beim Zugriff auf Array-Offset beim Wert vom Typ bool_ beim Zugriff auf bestimmte nicht vorhandene Kategoriepfade für bekannte Produkte in PHP 7.4.
* **ACSD-47332** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Behebt das Problem, dass cron mit einem Fehler fehlschlägt, der nur gemeldet wird, wenn zwischen 00:00 und 00:59 UTC ausgeführt wird.
* **ACSD-47280** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass das Deaktivieren der Funktion „Freigegebener Katalog“ für einen bestimmten Bereich nicht ordnungsgemäß funktioniert.
* **ACSD-47106** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, dass ein Wert nicht in einem neuen benutzerdefinierten Attribut auf einer Unternehmenserstellungsseite gespeichert werden kann.
* Aktualisierter Patch: ACSD-45143.

## v1.1.21 {#v1-1-21}

* **ACSD-46809** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6) - Es wird das Problem behoben, bei dem Benutzende beim Zuweisen einer großen Anzahl von Produktquellen einen Fehler erhalten.
* **ACSD-46856** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Verbessert die Leistung bei der Aktualisierung der Stufenpreise über „System“ > „Konfiguration“ > „Importieren“ > „Erweiterte Preise“.
* **ACSD-46541** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4) - Es wurde das Problem behoben, dass ein Administrator bzw. eine Administratorin keine Gutschrift erstellen kann, wenn ein Auftragselement gelöscht wird.
* **ACSD-46581** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Behebt das Problem, dass die geschätzte Steuersumme nicht aktualisiert wird, nachdem ein Land im Warenkorb ausgewählt wurde.
* **ACSD-46618** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass das Produktlisten-Widget für einen angemeldeten Kunden falsche zwischengespeicherte Preise anzeigt.
* **ACSD-46674** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Es wurde das Problem behoben, dass benutzerdefinierte Optionen eines Bildtyps in Kunden-E-Mails als HTML angezeigt wurden.
* **ACSD-46988** (für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6) - Es wurde das Problem behoben, bei dem die GraphQL-API-Anfrage „currency“ für eine benutzerdefinierte Währung NULL-Werte zurückgibt.
* **ACSD-47076** (für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5) - Behebt das Problem, dass Vimeo-Videos nicht in der Storefront abgespielt werden können.
* **ACSD-45071** (für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4) - Es wird das Problem behoben, bei dem die Standardquelle dem Produkt während des Imports hinzugefügt wird.
* **AC-3023** (für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6) - Aktualisieren des DHL-Schemas auf die neueste Version 10.0.
* Aktualisierte Patches: MDVA-42584.
* Patches ersetzt: MDVA-36572, ACSD-45241.

## v1.1.20 {#v1-1-20}

* **ACSD-46520** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.5*) - Es wurde das Problem behoben, dass Benutzende bei der Rückerstattung über das Store-Guthaben einen falschen Bestellstatus erhalten.
* **ACSD-46703** (*für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem es nicht möglich war, benutzerdefinierte Optionen per Drag-and-Drop auf eine Produktbearbeitungsseite zu ziehen.
* **ACSD-44851** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6*) - Es wurde das Problem behoben, dass eine Kategorie mit Unterkategorien nicht geöffnet oder erweitert werden kann.
* **ACSD-46815** (*für Adobe Commerce und Magento Open Source >=2.4.5 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem die Kategoriestrukturanforderung auf 20 Kategorien beschränkt war.
* **ACSD-45675** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem der Produktexport Kategorienamen aus dem Bereich *Standardspeicheransicht* verwendet.
* **ACSD-46869** (*für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.6*) - Behebt das Problem, dass ein konfigurierbares Produkt in einem Warenkorb nicht über eine *PUT-REST-API*-Anfrage aktualisiert wird, ohne die Produktmenge zu ändern.
* **MDVA-42768-V2** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem konfigurierbares Produkt den regulären Preis als *0* anzeigt, wenn *Nicht vorrätig anzeigen* *Ja* ist.
* Aktualisierte Patches: MDVA-44562, ACSD-46213, MDVA-41305, MDVA-38346, MDVA-13203.
* Veralteter Patch: MDVA-42768.

## v1.1.19 {#v1-1-19}

* **ACSD-46213** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem die Kategoriestrukturanforderung auf 20 Kategorien beschränkt war.
* **ACSD-45781** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.2*) - Es wurde das Problem behoben, dass das Suchfeld für die Storefront auf Mobilgeräten nicht angezeigt wird.
* **ACSD-46192** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;2.4.5*) - Behebt das Problem bei der Verwendung des Endpunkts `async/bulk/V1/configurable-products/bySku/options`.
* **ACSD-46404** (*für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5*) - Es wurde das Problem behoben, dass sich ein Admin-Benutzer nach einem Upgrade auf 2.4.4 nicht anmelden kann.
* Aktualisierte Patches: MDVA-41305, MDVA-38626, MDVA-38728, MDVA-41061-V4, MDVA-42269, MDVA-39305.

## v1.1.18 {#v1-1-18}

* **ACSD-45817** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem eine GraphQL-Produktmutation für einen bestimmten Store alle konfigurierbaren Varianten zurückgibt, einschließlich der Varianten, die dem angeforderten Store nicht zugewiesen sind.
* **ACSD-46146** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.6*) - Es wurde das Problem behoben, dass zwei E-Mails zur Bestellbestätigung nach einer Bestellung vom Administrator versendet wurden.
* **ACSD-45255** (*für Adobe Commerce >=2.4.3 &lt;2.4.6*) - Behebt eine Ausnahme auf der Seite „Low Stock Report“ für einen Benutzer mit eingeschränktem Administratorzugriff.
* **ACSD-45488** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem ein konfigurierbares Produkt mit mehreren Quellen nicht automatisch auf Lager zurückgegeben wird.
* **ACSD-45754** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem Belohnungspunkte nach Anwenden eines Coupons auf den Warenkorb nicht hinzugefügt wurden.
* **ACSD-45849** (*für Adobe Commerce >=2.4.3 &lt;2.4.4*) - Behebt das Problem, dass Videometadaten nach einer Staging-Aktualisierung verloren gehen.
* **ACSD-45257** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.4*) - Behebt das Problem, dass GraphQL den Warenkorbabschlag nicht korrekt anzeigt.
* **ACSD-44938** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4*) - Es wurde das Problem behoben, dass `VAT_ID` in einer GraphQL-Anfrage für einen Gastbenutzer nicht angewendet werden kann.
* Aktualisierte Patches: MDVA-43417.

## v1.1.17 {#v1-1-17}

* **ACSD-45241** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die Lagermenge für ein virtuelles Produkt nach der Erstellung einer Gutschrift falsch berechnet wurde.
* **ACSD-43887** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem auf der Kassenzahlungsseite falsche Details angezeigt werden, wenn Bestellungen für Unternehmen aktiviert sind.
* **ACSD-45143** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die `setShippingAddressesOnCart`-Mutation das Festlegen des numerischen Regionen-Codes als *Region* nicht zulässt.
* **ACSD-44591** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.6*) - Behebt den Fehler, der auftritt, wenn eine Bestellung ohne CAPTCHA-Bestätigung aufgegeben wird.
* **ACSD-45520** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem Farbfeldoptionen auf der Produktdetailseite nicht vorausgewählt sind, wenn ein Benutzer konfigurierbare Produkte aus dem Warenkorb bearbeitet.
* **ACSD-45169** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.6*) - Behebt das Problem, dass [!DNL Visual Merchandiser] nach Anwendung eines Staging-Updates für ein konfigurierbares Produkt nicht den korrekten Bestand und Preis anzeigt.
* **ACSD-45424** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.6*) - Behebt das Problem, dass nach einer teilweisen Rückerstattung (Gutschrift) eine falsche Reservierungskompensation erstellt wird.
* **MDVA-42807** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;2.4.6*) - Es wurde das Problem behoben, bei dem das benutzerdefinierte Währungszeichen nicht auf der Storefront angezeigt wird.
* Aktualisierte Patches: MDVA-42689, AC-3022.

## v1.1.16 {#v1-1-16}

* **MDVA-44703** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die Bestellsummen im Bericht Bestellungen für den eingeschränkten Admin-Benutzer falsch berechnet wurden.
* **MDVA-44940** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Behebt den SQL-Fehler, der beim Speichern der Kategorie über den Administrator auftritt.
* **MDVA-44562** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.2-p2*) - Es wurde das Problem behoben, bei dem die nicht standardmäßige Store-ID für Angebotselemente trotz der GraphQL-Anfrage, die von der nicht standardmäßigen Store-Ansicht stammt, von der standardmäßigen Store-ID überschrieben wird.
* **MDVA-43167** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, dass die Massenaktion „Raster für Admin-Bestellungen“ nicht für die mehrseitige Ausführung gilt, wenn der Admin-Benutzer alle Bestellungen auswählt.
* **MDVA-44044** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.2-p2*) - Behebt das Problem, dass ein Produkt nicht auf der Kategorieseite angezeigt wird, nachdem es einer neuen Website zugewiesen wurde.
* **MDVA-42509** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;2.4.4*) - Es wurde das Problem behoben, dass für eine Schnellbestellung keine CSV hochgeladen werden konnte, was zu einem Fehler *Cookie kann nicht gesendet werden* führte.
* Aktualisierte Patches: MDVA-41061, MDVA-42584.
* Das Präfix für die neuen [!DNL Quality Patches Tool] Patches wird aufgrund interner Prozessänderungen von *MDVA* in *ACSD* geändert.

## v1.1.15 {#v1-1-15}

* **MDVA-40961** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Es wurde das Problem behoben, dass ein zusätzliches Element nicht zum Warenkorb hinzugefügt werden kann, wenn sich die Mindestmenge des Elements bereits im Warenkorb befindet.
* **MDVA-44887** (*für Adobe Commerce und Magento Open Source >=2.4.4 &lt;2.4.5*) - Behebt den *Nicht abgefangenen Syntaxfehler: Unerwartetes Token &#39;const&#39;*-Fehler im Admin-Bedienfeld.
* **MDVA-43718** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Fehlerbehebungen *Der Benutzer ist nicht berechtigt, auf %Ressourcen zuzugreifen.* Fehler, der beim Zugriff auf einen freigegebenen Katalog über eine benutzerdefinierte Integration angezeigt wird.
* **MDVA-44660** (*für Adobe Commerce und Magento Open Source >=2.4.2-p1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Zeichen für einen gravierenden Akzent (\`) nicht für den Vor- und Nachnamen eines Kunden verwendet werden konnte.
* **MDVA-40896** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Behebt den *Fehler: TypeError: Argument 3 wurde an Magento*-Fehler in der asynchronen Produkt-Bulk-API übergeben.
* **MDVA-38559** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.3*) - Behebt den */V1/customers/search API*-Fehler bei Kunden mit mehr als einem Abonnement.
* **MDVA-44533** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem der Rabatt fälschlicherweise auf ein untergeordnetes Bundle-Produkt angewendet wurde.
* Aktualisierte Patches: MDVA-41061, MDVA-42269.

## v1.1.14 {#v1-1-14}

* **MDVA-43983** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Produkte *nicht einzeln sichtbar* weiterhin in den Ergebnissen der erweiterten Katalogsuche angezeigt werden.
* **MDVA-44100** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Behebt das Problem, dass alle FPTs dem letzten Produkt im Warenkorb zugewiesen und für andere Produkte zurückgesetzt werden.
* **MDVA-43605** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Bestelldaten bei Verwendung der REST-API negative Werte für Zeilensummen zurückgeben.
* **MDVA-43102** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die verkaufsfähige Menge nicht korrekt aktualisiert wurde, wenn eine Rückerstattung über die REST-API erfolgt.
* **MDVA-43178** (*für Adobe Commerce und Magento Open Source >=2.4.3-p2 &lt;2.4.5*) - Es wurde das Problem behoben, dass ein Kunden-Token für einen benutzerdefinierten Store nicht in GraphQL abgerufen werden kann.
* **MDVA-43859** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Fehler *Keine solche Entität mit customerId =* protokolliert wird, wenn ein gelöschter Kunde versucht, sich anzumelden.
* **MDVA-44147** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem eine GraphQL-Anfrage keine Anforderungslisten zurückgibt.
* **MDVA-44505** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.3*) - Behebt die Probleme, bei denen GraphQL bei der Anwendung von Belohnungspunkten die Gesamtsumme nicht aktualisiert und bei denen Ladenguthaben während der Bestellplatzierung mehrmals angewendet wird.
* Aktualisierte Patches: MDVA-29148, MDVA-36464-V5, MDVA-42584, MDVA-39993-V2.

## v1.1.13 {#v1-1-13}

* **MDVA-42969** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem die zugehörige Produktregel nur funktioniert, wenn das Kundensegment auf *Alle* gesetzt ist.
* **MDVA-39605** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.5*) - Es wurde das Problem behoben, dass die Redis-Cache-TTL (Ablaufdatum) einen falschen Wert aufweist.
* **MDVA-43862** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Kunde Warenkorbelemente aufgrund eines GraphQL-*UpdateCartItems-Mutationsfehlers* nicht aktualisieren kann.
* **MDVA-43824** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.7-p3 || >=2.4.1 &lt;2.4.5*) - Behebt das Problem, dass bei der Stornierung von Bestellungen mit einem Rabatt ein Fehler auftritt.
* **MDVA-43451** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Fehler *Der angeforderte Speicher wurde nicht gefunden. Überprüfen Sie den Store und versuchen Sie es erneut.* Wird beim Konfigurieren eines freigegebenen Katalogs für eine bestimmte Website angezeigt.
* **MDVA-43491** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die Basisbildbeschriftung beim Importieren von Produkten für eine Website mit mehreren Geschäften nicht aktualisiert wird.
* **MDVA-43601** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Behebt das Problem mit fehlenden Triggern nach vollständiger Neuindizierung.
* **MDVA-42046** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;=2.3.5-p2 || >=2.4.0 &lt;2.4.5*) - Behebt das Problem, dass beim Aktualisieren eines Produkts einem Produktattribut mit einem Datumseingabefeld ein falscher Wert zugewiesen wird.
* **MDVA-43935** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Upsell-Produkte zweimal angezeigt wurden.
* **MDVA-44188** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, dass vom System ausgestellte E-Mails mit `.-` in Adressen nicht gesendet wurden.
* **MDVA-42283** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Datums-/Uhrzeitformat im Admin-Auftragsraster für das französische Gebietsschema ungültig ist.
* Aktualisierte Patches: MDVA-41061-V2, MDVA-36309, MDVA-30862, MDVA-39713.
* Patches für Metadaten für [!DNL Site-Wide Analysis Tool] hinzugefügt.

## v1.1.12 {#v1-1-12}

* **MDVA-39713** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.3.6*) - Es wurde das Problem behoben, durch das Benutzende die Startzeit für ein aktives geplantes Update bearbeiten konnten.
* **MDVA-42410** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem in Couponberichten nur die standardmäßige Basiswährung angezeigt wurde.
* **MDVA-41136** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Ablaufdatum von `mage-cache-sessid` nicht verlängert wurde, was zu einer Bereinigung der Kundendaten führte.
* **MDVA-39993** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;=2.3.7-p2 || >=2.4.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Inventaränderungen, die über die API vorgenommen wurden, nicht auf der Produktseite im Frontend widergespiegelt werden.
* **MDVA-42855** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, dass beim Checkout keine neue Kundenadresse im Adressbuch gespeichert wird.
* **MDVA-42645** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Administrator Prämienpunkte nicht zurückerstatten kann, wenn die Funktion „Gutschrift speichern“ deaktiviert ist.
* **MDVA-43414** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.7-p2*) - Behebt den schwerwiegenden PHP-Fehler, der beim Ausführen der `inventory.reservations.updateSalabilityStatus`-Warteschlange Consumer für numerische SKUs auftritt.
* **MDVA-41628** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.5*) - Es wurde das Problem behoben, dass bestehende Administratoren mit Zugriffsbeschränkungen auf die neuen Ressourcen zugreifen können, wenn neue Module hinzugefügt werden.
* **MDVA-43348** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die GraphQL-Anfrage für Geschenkkarten einen Fehler anzeigte, wenn `gift_card_options` *uid* enthielt.
* **MDVA-39546** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Startdatum für die Staging-Aktualisierung während der Bearbeitung auf ein früheres Datum als das aktuelle Datum festgelegt werden konnte.
* **MDVA-42950** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, dass Videos auf der Produktseite nicht wiedergegeben wurden.
* **MDVA-42689** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Adobe Commerce beim Aktualisieren von Produktkategorien während des Imports einen Fehler *Integritätsbeschränkungsverletzung* ausgibt.
* **MDVA-41229** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, durch das im Backend verfügbare Bilder nach dem Import konfigurierbarer Produkte nicht im Frontend angezeigt wurden.
* **MDVA-43731** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem *Suchsynonyme* nicht mehr funktionieren, wenn in *Mindestbegriffen ein Wert hinzugefügt wurde, der übereinstimmt*.
* **MDVA-43232** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Sortieren von Produkten in [!DNL Visual Merchandiser] nach dem Sonderpreis Nach unten/oben beim Speichern der Kategorie einen Fehler verursacht.
* **MDVA-43726** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem die Katalogpreisregel, die auf der Attributübereinstimmung auf Speicherebene basiert, nach einer teilweisen Neuindizierung nicht angewendet werden konnte.
* Aktualisierte Patches: MDVA-36464, MDVA-37478, MDVA-38608.
* Patches für Metadaten für [!DNL Site-Wide Analysis Tool] hinzugefügt.

## v1.1.11 {#v1-1-11}

* **MDVA-42790** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Produktpreisattribute für eine bestimmte Website nicht über die REST-API aktualisiert werden können.
* **MDVA-41350** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wird das Problem behoben, bei dem eine Ausnahme ausgelöst wird, wenn ein Admin-Benutzer mit eingeschränktem Zugriff ein Produkt außerhalb seines Rollenbereichs nach SKU in einer Bestellung hinzufügt.
* **MDVA-42269** (*für Adobe Commerce und Magento Open Source >=2.4.3-p1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem ein Administrator bzw. eine Administratorin sich aufgrund des *TypeError: strtotime() nicht beim Admin anmelden kann, wenn der Parameter 1 eine Zeichenfolge ist, wobei der Fehler „null“ ausgegeben wurde*.
* **MDVA-40830** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem das Store-Guthaben bei der Auftragserteilung mehrmals angewendet wurde.
* **MDVA-42237** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, dass ein konfigurierbarer Sonderpreis für ein Produkt nach Änderungen am Unterproduktpreis nicht aktualisiert wurde.
* **MDVA-42520** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Behebt das Problem, dass der Steuersatz zweimal angewendet wird, wenn *Grenzüberschreitenden Handel aktivieren* verwendet wird.
* Aktualisierte Patches: MDVA-27239, MDVA-39305, MDVA-41236, MDVA-36832.
* Veralteter Patch: MDVA-37725.

## v1.1.10 {#v1-1-10}

* **MDVA-38728** (*für Adobe Commerce und Magento Open Source >=2.3.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem eine Massenattribut-Aktualisierung eine URL-Umschreibung für den Standardspeicher nur nach einer Änderung der *Produktsichtbarkeit* erzeugt.
* **MDVA-43091** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die Bestellung eines Bundle-Produkts beim Administrator im Backend zu dem Fehler führte *Für dieses Produkt kann keine Dezimalmenge verwendet werden*.
* **MDVA-40816** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem verwandte Produktregeln Produkte aus Kategorien anzeigen, die in den Regelbedingungen nicht definiert wurden.
* **MDVA-41305** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die GraphQL-Mutation nach dem Hinzufügen zur Wunschliste keine konfigurierbaren Produktoptionen zurückgibt.
* **MDVA-39181** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem verwandte Produktregeln Produkte aus Kategorien anzeigen, die in den Regelbedingungen nicht definiert wurden.
* **MDVA-42584** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem der konfigurierbare Lagerstatus im Backend nach dem Ändern der Menge und des Lagerstatus über den Import oder die API nicht aktualisiert wurde.
* **MDVA-40175** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.3*) - Behebt das Problem, dass *Klicken, um Versandmethode zu ändern* keine Optionsfelder anzeigt, um Versandmethoden während der Neubestellung im Admin auszuwählen.
* **MDVA-42768** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem konfigurierbares Produkt den regulären Preis als 0 anzeigt, wenn *Nicht vorrätig anzeigen* „Ja“ ist.
* **MDVA-43201** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem bei der Kundenanmeldung bei der Verwendung des DOB-Attributs mit bestimmten Gebietsschemata ein Fehler auftritt.
* Aktualisierte Patches: MDVA-35092, MDVA-33970.

## v1.1.9 {#v1-1-9}

* **MDVA-38346** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.5*) - Es wurde das Problem behoben, dass Datumsfilter nicht richtig funktionieren, wenn die Adobe Commerce-Zeitzone sich von der Zeitzone der lokalen Umgebung unterscheidet.
* **MDVA-42657** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Admin-Benutzende in den Bedingungen des Kundensegments keine Kategorien auswählen konnten.
* **MDVA-42806** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem jedes Mal, wenn ein bestehendes Unternehmen über die REST-API aktualisiert wird, eine E-Mail zur *Neuregistrierung eines Unternehmens* gesendet wird.
* **MDVA-37984** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem die Funktion [!DNL Visual Merchandiser] *Produkt nach Regel abgleichen* Produkte nicht korrekt mit Staging-Updates filtert.
* **MDVA-40488** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, dass konfigurierbare Produkte mit nicht vorrätigen untergeordneten Produkten nicht in der richtigen Preisspanne angezeigt wurden.
* **MDVA-42507** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Vollseiten-Cache nach der Anwendung der Staging-Aktualisierung für die Warenkorbregel bereinigt wurde.
* **MDVA-39163** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem Versandmethoden nicht verfügbar sind, wenn ein neuer Benutzer registriert wird und Produkte im Warenkorb aus der Gastsitzung stammen.
* **MDVA-38626** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;2.4.5*) - Es wurde das Problem behoben, bei dem der Administrator bzw. die Administratorin nicht in der Lage war, über die [!DNL PayPal Payflow Pro]-Zahlung eine Bestellung im Backend aufzugeben.
* **MDVA-38666** (*für Adobe Commerce und Magento Open Source >=2.3.2 &lt;2.3.6*) - Es wurde das Problem behoben, durch das Admin-Benutzende die konfigurierbaren Produktoptionen im Warenkorb des Kunden nicht ändern konnten.
* **MDVA-38526** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Admin-Benutzende nicht auf [!DNL Site-Wide Analysis tool] zugreifen können.
* Aktualisierte Patches: MDVA-40101.

## v1.1.8 {#v1-1-8}

* **MDVA-41215** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Behebt das Problem, dass Benutzer den Fehler „500“ erhalten, nachdem sie das Cookie *mage-messages* gesetzt haben, falls es bereits vorhanden ist, es jedoch keine neuen Nachrichten gibt.
* **MDVA-41139** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;2.4.4*) - Es wurde das Problem behoben, dass konfigurierbare Produkte nach dem Produktimport nicht mehr vorrätig sind, wenn die Menge eines einfachen Produkts für eine der Quellen 0 beträgt.
* **MDVA-42326** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.7-p2 || >=2.4.1 &lt;2.4.4*) - Behebt das Problem, dass Kunden nach einem Sitzungs-Timeout einen Fehler beim Checkout erhalten, selbst wenn der persistente Warenkorb aktiviert ist.
* **MDVA-42341** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die GraphQL-Abfrage `categoryList` die Ergebnisse nicht filtert, wenn eine Anfrage die Store-Kopfzeile hat.
* **MDVA-38393** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Katalogregeln für ein konfigurierbares Produkt nicht mehr funktionieren, wenn dessen einfaches Produkt umbenannt wird.
* **MDVA-39153** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem ein Rabattbetrag bei der Neubestellung in der Admin falsch berechnet wurde.
* Aktualisierte Patches: MDVA-28993, MDVA-41061, MDVA-35984.

## v1.1.7 {#v1-1-7}

* **MDVA-39711** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.3*) - Es wurde das Problem behoben, dass Admin-Benutzer nach dem Löschen der Website nicht auf das Raster des Kunden zugreifen können.
* **MDVA-40311** (*für Adobe Commerce und Magento Open Source >=2.4.2-p2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Admin-Benutzer die Fehlermeldung erhalten *Ungültiger Sicherheits- oder Formularschlüssel. Bitte aktualisieren Sie die Seite* nach der Anmeldung bei der Administratorin bzw. dem Administrator, wenn der benutzerdefinierte Administratorpfad konfiguriert und der geheime Schlüssel aktiviert ist.
* **MDVA-41631** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Benutzende beim Versuch, Bestellinformationen ohne optionalen *Telefonwert* über GraphQL abzurufen, einen Fehler erhalten.
* **MDVA-27239** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.3.6*) - Es wurde das Problem behoben, dass Crosssell-Produkte nicht angezeigt wurden.
* Aktualisierte Patches: MDVA-37068, MDVA-35254, MDVA-41164, MDVA-37916, MDVA-37478, MDVA-34551, MDVA-31791.

## v1.1.6 {#v1-1-6}

* **MDVA-40550** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.4.4*) - Behebt das Problem mit fehlenden Produkten im Frontend während der Neuindizierung.
* **MDVA-40120** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die GraphQL-Sortierung nach DESC/ASC nicht mit Produkten mit gleicher Relevanz oder demselben Preis funktionierte.
* **MDVA-41399** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;2.4.2*) - Behebt das Problem, dass Admin-Benutzer nicht auf die Seite *Warenkorb verwalten* zugreifen können, wenn ein Kunde ein Produkt auf die Wunschliste hinzufügt.
* **MDVA-40609** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Behebt das Problem, dass deaktivierte Produktdaten in der `cataloginventory_stock_status`-Indextabelle fehlen und falsche deaktivierte Produktmengen angezeigt werden.
* **MDVA-39031** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem das Hinzufügen eines Produkts zum Warenkorb über GraphQL möglich ist, selbst wenn es nicht der Ziel-Website zugewiesen ist.
* **MDVA-41597** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wird das Problem behoben, bei dem Benutzende einen Fehler erhalten, wenn mit GraphQL mehr als ein konfigurierbares Produkt zum Warenkorb hinzugefügt wird.
* **MDVA-27456** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.3.7*) - Es wurde das Problem behoben, bei dem Benutzende beim Versuch, [!DNL Swagger] zu laden, einen Fehler erhalten.
* **MDVA-32776** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.2*) - Der Lagerstatus wird nicht aktualisiert, wenn eine Bestellung aufgegeben, aber nicht versendet wird.
* **MDVA-30862** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.0*) - Behebt das Problem mit dem falschen Bestelldatum auf der gedruckten PDF-Rechnung.
* Die Indexseite für [!DNL Quality Patch Tool] wurde verbessert. Es wurde eine bequeme Suche und Filterung für [!DNL quality patches] bei der neuesten Version des Tools hinzugefügt.
* Aktualisierte Patches: MDVA-33382, MDVA-39482.

## v1.1.5 {#v1-1-5}

* **MDVA-41236** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem es nicht möglich war, ein neues oder ein vorhandenes geplantes Update für ein Produkt zu erstellen, wenn das Enddatum zuvor entfernt wurde.
* **MDVA-41046** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, dass einfache Produkte mit benutzerdefinierten Optionen für die Zuweisung zu konfigurierbaren/gruppierten Produkten verfügbar sind.
* **MDVA-40545** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, dass nur der erste Knoten für eine Seite abgerufen wurde, selbst wenn für dieselbe Seite mehr als ein Knoten vorhanden war.
* **MDVA-41164** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3-p1*) - Es wurde das Problem behoben, bei dem ein Administrator bzw. eine Administratorin ein Unternehmen nicht mit einem benutzerdefinierten Kunden-Attribut vom Typ „Datei“ oder „Bild“ speichern oder bearbeiten konnte.
* **MDVA-39229** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Behebt das Problem, das nach der Aktualisierung der Startzeit des Staging-Updates für Katalogregeln den folgenden Fehler verursacht: *Cron Job staging_synchronize_entities_period hat einen Fehler: Das aktive Update kann nicht gelöscht werden.*
* **MDVA-40619** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Änderungen an der CMS-Seitenhierarchie einen 500-Fehler verursachen, wenn versucht wurde, eine Inline-Bearbeitung auf einer CMS-Seite durchzuführen.
* **MDVA-41061** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem der Lagerstatus auf „skalierbar“ zurückgesetzt wurde, wenn ein Produkt vom Administrator gespeichert wurde.
* **MDVA-31763** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Katalogpreisregeln bis zur manuellen Neuindizierung zurückgesetzt (oder nicht angewendet) wurden.
* **MDVA-37748** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem eine GraphQL-Abfrage Produkte zurückgibt, die keinem freigegebenen Katalog zugewiesen sind.

## v1.1.4 {#v1-1-4}

* **MDVA-40399** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, dass Teilrechnungen für dieselbe Bestellung nicht gleichzeitig über die REST-API erstellt werden können.
* **MDVA-40101** (*für Adobe Commerce und Magento Open Source >=2.3.2 &lt;2.4.0*) - Es wurde das Problem behoben, bei dem Artikel nach einer erfolgreichen Bestellplatzierung per [!DNL PayPal Express] Checkout nicht aus dem Mini-Warenkorb entfernt wurden.
* **MDVA-40401** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.7-p2 || >=2.4.1 &lt;2.4.4*) - Behebt das Problem, dass sich der Couponnutzungswert auch dann ändert, wenn eine Bestellung fehlschlägt.
* **MDVA-40537** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;=2.4.0-p1*) - Es wurde das Problem behoben, bei dem beim Erstellen einer Store-Ansicht Benutzende einen Fehler erhalten, wenn mehrere CMS-Seiten mit demselben URL-Schlüssel vorhanden sind.
* **MDVA-37725** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;=2.4.3-p1*) - Es wurde das Problem behoben, bei dem E-Mails zu asynchronen Bestellungen, die von nicht standardmäßigen Websites gesendet wurden, Logo-URLs von der Standard-Website enthalten.
* **MDVA-39482** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.7-p2 || >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, dass ein Produkt nicht vorrätig ist, wenn es mit „0“ Menge importiert wurde, wenn Nachbestellungen aktiviert waren.
* **MDVA-40435** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;2.4.4*) - Behebt das Problem mit einem falschen Rabatt auf Paketprodukte mit dynamischen Preisen, wenn sie über GraphQL angewendet werden.
* **MC-42528** (*für Adobe Commerce und Magento Open Source >=2.4.3 &lt;=2.4.3-p1*) - Es wurde das Problem behoben, bei dem die GraphQL-Abfrage `categoryList` sowohl zugewiesene als auch nicht zugewiesene Kategorien zurückgibt.
* **MDVA-29400** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;=2.3.7-p1 || >=2.4.0 &lt;=2.4.0-p1*) - Behebt das Problem mit duplizierten Bestellungen, die mit [!DNL PayPal Express Checkout] aufgegeben wurden.
* **MDVA-26005** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;=2.3.5-p2*) - Es wurde das Problem behoben, bei dem es nicht möglich war, eine Kategorie in einer Kategoriestruktur für Warenkorbpreisregelbedingungen auszuwählen.
* **MDVA-25631** (*für Adobe Commerce und Magento Open Source >=2.3.3 &lt;=2.3.5-p2*) - Verbessert die Leistung beim Bearbeiten und Speichern von Kundensegmenten, die eine große Anzahl von Kunden enthalten.

## v1.1.3 {#v1-1-3}

* **MDVA-40262** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem GraphQL-Suchanfragen in beliebten Suchbegriffen in Admin nicht angezeigt wurden.
* **MDVA-40601** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;=2.4.2-p2*) - Es wurde ein Problem behoben, bei dem Benutzende einen Fehler erhalten, wenn sie versuchen, Informationen zur durch ein geplantes Update über GraphQL geänderten Kategorie abzurufen.
* **MDVA-37234** (*für Adobe Commerce und Magento Open Source >=2.3.5 &lt;2.4.0 || >=2.4.1 &lt;=2.4.2-p2*) - Behebt das Problem, dass beim mehrmaligen Hinzufügen eines Artikels zum Warenkorb (parallele Anfrage) für dieselbe SKU ein doppelter Zeileneintrag für dieselbe Warenkorb-ID erstellt wird.
* **MDVA-33606** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;=2.4.2-p2*) - Es wurde das Problem behoben, bei dem beim Speichern einer CMS-Seite, die einer Hierarchie zugewiesen wurde, der Fehler *Eindeutige Einschränkungsverletzung* auftritt.
* **MDVA-31590** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;=2.4.1-p1*) - Es wurde das Problem behoben, durch das Benutzer Attribute nicht stapelweise mithilfe asynchroner MySQL-Warteschlangen aktualisieren können.
* **MDVA-36309** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;=2.4.2-p2*) - Es wurde das Problem behoben, bei dem die Produktsuche nach Attributen in den Admin-Rastern langsam ist.

## v1.1.2 {#v1-1-2}

* **MDVA-38929** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem die Rechnung mit FPT eine falsche Gesamtsumme anzeigt, wenn die Bestellung über den Warenkorb bezahlt wird.
* **MDVA-37364** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;=2.4.3*) - Es wurde das Problem behoben, bei dem das benutzerdefinierte Kundenattribut vom Datentyp die Rasterbenutzeroberfläche des Kunden beschädigt.
* **MDVA-39195** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;=2.4.2-p2*) - Es wurde das Problem behoben, bei dem die Schaltfläche *Zum Warenkorb hinzufügen* auf der Kategorieseite inaktiv war, wenn die Umleitung zum Warenkorb aktiviert war.
* **MDVA-37115** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;=2.4.2-p2*) - Es wurde das Problem behoben, bei dem ein unnötiger *Hinweis, der nur 0 übrig blieb*, auf der konfigurierbaren Produktseite angezeigt wurde.
* **MDVA-39521** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Benutzende Versandadressen auf dem Warenkorb nicht mit einer leeren Telefonnummer über GraphQL festlegen können.
* **MDVA-39384** (*für Adobe Commerce und Magento Open Source >=2.3.1 &lt;=2.3.6 || >=2.4.1 &lt;=2.4.3*) - Es wurde das Problem behoben, bei dem das benutzerdefinierte Kundenattribut für einen Unternehmensbenutzer nicht gespeichert wurde.
* **MDVA-39043** (*für Adobe Commerce und Magento Open Source >=2.3.4 &lt;=2.4.3*) - Es wurde das Problem behoben, bei dem Admin-Benutzende mit eingeschränktem Zugriff beim Versuch, das Widget *Produkte* zur CMS-Seite hinzuzufügen, einen Fehler erhielten.
* **MDVA-39966** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;=2.3.5-p2 || >=2.4.0 &lt;=2.4.0-p1*) - Behebt das Problem bei der Bereitstellung falscher Gebietsschemata.
* **MDVA-38852** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;=2.3.5-p2*) - Es wurde das Problem behoben, durch das der Katalogbestand nach Design Tabellen für Aktualisierungen sperrt, die die Leistung in Fällen mit mehreren parallelen Bestellungen erheblich verringern.
* **MDVA-39986** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.3*) - Es wurde das Problem behoben, durch das Benutzende in der Admin von MacOS keine Bestellung über den Safari-Browser aufgeben konnten.
* **MDVA-38447** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.4*) - Es wurden zwei Probleme behoben: Wobei die *Nicht einzeln sichtbaren konfigurierbaren untergeordneten Produkte* in der GraphQL-Antwort zurückgegeben werden und die Abfrage von MySQL für GraphQL-Produkte mit dem Kategoriefilter optimiert wurde.
* **MDVA-40134** (*für Adobe Commerce und Magento Open Source >=2.4.2 &lt;2.4.3*) - Es wurde das Problem behoben, dass GraphQL bei aktiviertem freigegebenen Katalog keine verwandten Produkte zurückgibt.
* **MDVA-39935** (*für Adobe Commerce und Magento Open Source >=2.4.1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem GraphQL konfigurierbare untergeordnete Produkte zurückgibt, die auf Website-Ebene deaktiviert sind.

## v1.1.1 {#v1-1-1}

* **MDVA-36021** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem der Fehler *getId()*-Aufruf an eine Memberfunktion auf der Seite mit den Bestelldetails in Admin angezeigt wurde.
* **MDVA-34948** (*für Adobe Commerce und Magento Open Source >=2.3.6 &lt;=2.3.6-p1 || >=2.4.0 &lt;=2.4.0-p1*) - Behebt das Problem mit lang laufenden Abfragen, wie z. B. `GET_LOCK`.
* **MDVA-39305** (*für Adobe Commerce und Magento Open Source >=2.4.0 &lt;=2.4.2-p1*) - Es wurde das Problem behoben, bei dem sich registrierte Kunden nicht mit aktiviertem Google ReCaptcha anmelden können.
* **MDVA-37897** (*für Adobe Commerce und Magento Open Source >=2.3.0 &lt;2.4.4*) - Behebt das Problem mit einer falschen Umleitung, wenn ein Kunde versucht, Produkte mit Optionen aus dem Widget „Kürzlich angezeigt“ hinzuzufügen.

## v1.1.0 {#v1-1-0}

* Patch-Kategorien wurden eingeführt, um das Benutzererlebnis zu verbessern und die Suche nach erforderlichen Patches für Kunden zu erleichtern.
* Die Datei `patches.json` wurde in `support-patches.json` umbenannt.
* **MDVA-38799** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Es wurde das Problem behoben, dass herunterladbare Produkte nach der Erstellung eines Staging-Updates nicht gespeichert wurden.
* **MDVA-37592** (*für Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*) - Behebt das Problem, wenn die Sortierung nach Preis bei Produkten mit einem Nullpreis, der dem freigegebenen Katalog zugewiesen ist, nicht ordnungsgemäß funktioniert.
* **MDVA-38827** (*für Adobe Commerce >=2.3.3-p1 &lt;2.4.4*) - Es wurde das Problem behoben, bei dem Kundinnen und Kunden eine E-Mail mit einer Fehlermeldung erhalten, in der sie eine Bestellung erhalten haben.
