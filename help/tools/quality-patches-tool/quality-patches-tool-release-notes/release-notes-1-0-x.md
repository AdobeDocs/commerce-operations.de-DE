---
title: Quality Patches Tool v1.0.3-1.0.26 - Versionshinweise
description: Erfahren Sie mehr über die für Adobe Commerce verfügbaren Patches und die von ihnen gelösten Probleme.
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
source-git-commit: 869b216eb9aa41d61dccc2c4cfa2cb65e24212dc
workflow-type: tm+mt
source-wordcount: '5402'
ht-degree: 0%
---
# Quality Patches Tool v1.0.3-1.0.26 - Versionshinweise

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) stellt individuelle Patches bereit, die von Adobe und der Magento Open Source-Community entwickelt wurden. Damit können Sie allgemeine Informationen zu allen einzelnen Patches, die für die installierte Version von Adobe Commerce verfügbar sind, anwenden, zurücksetzen und anzeigen. Sie können Patches auf Adobe Commerce- und Magento Open Source-Projekte anwenden, unabhängig davon, wer den Patch entwickelt hat. Sie können beispielsweise einen von der Community entwickelten Patch auf Adobe Commerce-Projekte anwenden.

>[!INFO]
>
>Anweisungen zum Anwenden von Patches für Ihre Adobe Commerce-Projekte finden Sie unter [Patches anwenden](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=de#apply-individual-patches). Siehe [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Software-Update-Handbuch, um eine vollständige Liste der veröffentlichten Patches zu erhalten.

>[!INFO]
>
>Informationen zu [!DNL quality patches], das von der Community für Magento Open Source erstellt wurde, finden Sie in den [Versionshinweisen](https://github.com/magento/quality-patches/blob/master/community-release-notes.md).

## v1.0.26 {#v1-0-26}

* **MDVA-38468** (*für Adobe Commerce >=2.3.2 &lt;=2.3.5-p2*) - Behebt den Fehler beim Speichern von CMS-Seiten: *Element mit derselben ID PAGE_ID existiert bereits*.
* **MDVA-34680** (*für Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;2.4.3*) - Es wurde ein Problem behoben, bei dem die Erstellungszeit des Kundenkontos im Kundenraster nicht korrekt gefiltert wurde.
* **MDVA-37068** (*für Adobe Commerce >=2.3.1 &lt;2.4.4*) - Behebt das Problem, dass der falsche Steuersatz angezeigt wird, wenn der Warenkorb nur virtuelle Produkte enthält.
* **MDVA-38608** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Es wurde das Problem behoben, dass temporäre Tabellen nicht gelöscht werden, wenn die Neuindizierung nicht erfolgreich abgeschlossen wurde.
* **MDVA-38308** (*für Adobe Commerce >=2.3.5 &lt;=2.3.6-p1 || >=2.4.0 &lt;=2.4.1-p1 || >=2.4.2 &lt;2.4.4*) - Behebt die Probleme beim Hinzufügen von [!DNL Vimeo] Videos zu Produkten.

## v1.0.25 {#v1-0-25}

* **MDVA-37916** (*für Adobe Commerce >=2.3.6 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem der Kunde bei Verwendung der [!DNL Paypal Payment Advanced]-Methode nicht zur Zahlungsbestätigungsseite weitergeleitet wird.
* **MDVA-37082** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem, wenn beim Speichern des benutzerdefinierten Bestands gruppierter Produkte das Produkt im Frontend nicht vorrätig angezeigt wird.
* **MDVA-36572** (*für Adobe Commerce >=2.3.5 &lt;2.4.3*) - Behebt das Problem, wenn Aktualisierungen von Gutschriften nicht mehr zu doppelten Produktreservierungsaktualisierungen in der Datenbank führen.
* **MDVA-38132** (*für Adobe Commerce >=2.3.3 &lt;2.4.3*) - Behebt das Problem, wenn das Admin-Bedienfeld aufgrund eines *Fehlers zu viele Weiterleitungen* nicht erreichbar ist.
* **MDVA-38270** (*für Adobe Commerce >=2.4.1 &lt;2.4.3*) - Behebt das Problem mit fehlenden Geschenkkarteninformationen in der Bestellsumme in GraphQL.

## v1.0.24 {#v1-0-24}

* **MDVA-37779** (*für Adobe Commerce >=2.4.2 &lt;=2.4.4*) - Behebt das Problem beim Hinzufügen eines konfigurierbaren Produkts zum Warenkorb über GraphQL, wenn die Website-ID nicht mit der Store-ID übereinstimmt.
* **MDVA-36832** (*für Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Behebt das Problem, dass Bilder auf Seiten dupliziert werden, wenn die Ansichtsbreite 768 Pixel beträgt.
* **MDVA-37874** (*für Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;=2.4.2-p1*) - Behebt das Problem, dass *Fester Rabattbetrag für den gesamten Warenkorb* fälschlicherweise auf ein Bundle-Produkt angewendet wird, das mehr als eine Option enthält.
* **MDVA-37913** (*für Adobe Commerce >=2.3.0 &lt;=2.4.0-p1*) - Behebt das Problem, dass herunterladbare Links verschwinden, wenn das herunterladbare Produkt über die API aktualisiert wird.
* **MDVA-34330** (*für Adobe Commerce >=2.3.1 &lt;=2.4.2-p1*) - Es wurde das Problem behoben, bei dem Bestellungen im Raster Bestellungen nicht nach der Admin-Zeitzone gefiltert wurden.

## v1.0.23 {#v1-0-23}

* **MDVA-37478** (*für Adobe Commerce >=2.3.0 &lt;=2.3.7*) - Behebt das Problem, dass Adobe Commerce beim Erstellen einer Teilrechnung für Bestellungen, die mit der Zahlungsmethode *Zahlung auf Konto* über die REST-API aufgegeben wurden, einen Fehler ausgibt.
* **MDVA-37362** (*für Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Es wurde das Problem behoben, bei dem konfigurierbare Produktoptionenwerte und Variantenattributwerte in der GraphQL-Antwort leer waren.
* **MDVA-37288** (*für Adobe Commerce 2.4.2*) - Es wurde das Problem behoben, bei dem nach einer GraphQL-Anfrage falsche Stufenpreise zurückgegeben wurden.
* **MDVA-37225** (*für Adobe Commerce >=2.4.1 &lt;=2.4.2-p1*) - Behebt das Problem, dass der Upload-Prozess bei der schnellen Bestellerstellung hängen bleibt, wenn in importierten SKUs ein ganzzahliger Wert vorhanden ist.
* **MDVA-37224** (*für Adobe Commerce >=2.3.3 &lt;=2.4.2-p1*) - Es wurde das Problem behoben, dass Kunden für ein verhandelbares Angebot mit [!DNL PayFlow Pro] nicht mit einem anderen Produkt im Warenkorb bezahlen können.
* **MDVA-36286** (*für Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*) - Behebt das Problem, dass die Widget-Vorschau für Page Builder-Produkte unterbrochen wird, wenn dieselbe SKU in Unterkategorien eine andere Position einnimmt.
* **MDVA-30186** (*für Adobe Commerce >=2.3.4 &lt;=2.3.5-p2, >=2.4.0 &lt;=2.4.0-p1, >=2.4.2 &lt;=2.4.2-p1*) - Behebt das Problem, bei dem Attributoptionen in der GraphQL-Antwort nach Optionswert anstatt nach Attributelementanzahl sortiert werden.

## v1.0.22 {#v1-0-22}

* **MDVA-36718** (*für Adobe Commerce >=2.3.0 &lt;=2.4.2*) - Es wurde das Problem behoben, bei dem die alten benutzerdefinierten Optionen nach der Änderung über die API erhalten bleiben.
* **MDVA-35773** (*für Adobe Commerce >=2.3.6 &lt;=2.3.6-p1 || >=2.4.1 &lt;=2.4.2*) - Behebt das Problem, dass die Gesamtsumme auf der Rechnung für Bestellungen mit 100 % Rabatt nicht als Null angezeigt wird.
* **MDVA-36833** (*für Adobe Commerce 2.4.2*) - Behebt das Problem, dass in Suchergebnissen nach dem Ausschließen einiger Produkte aus dem freigegebenen Katalog zufällig eine Anzahl von Produkten pro Seite angezeigt wird.
* **MDVA-37182** (*für Adobe Commerce >=2.4.1 &lt;=2.4.2*) - Es wurde das Problem behoben, dass sowohl in [!DNL Elasticsearch] Version 6 als auch in Version 7 falsche Suchergebnisse abgerufen wurden.
* **MDVA-36253** (*für Adobe Commerce >=2.4.0 &lt;=2.4.1-p1*) - Es wurde das Problem behoben, bei dem nach dem Löschen des Artikels im Mini-Warenkorb die falsche Zwischensumme angezeigt wurde.
* **MDVA-36853** (*für Adobe Commerce 2.4.2*) - Behebt das Problem, dass beim Laden großer Mediensammlungen keine Bilder angezeigt werden.

## v1.0.21 {#v1-0-21}

* **MDVA-34665** (*für Adobe Commerce >=2.3.4 &lt;=2.3.4-p2*) - Behebt das Problem mit fehlenden gebündelten Produkten auf Kategorieseiten.
* **MDVA-36615** (*für Adobe Commerce 2.4.2*) - Behebt das Problem mit der falschen Produktzahl im Admin-Produktraster.
* **MDVA-36464** (*für Adobe Commerce >=2.4.0 &lt;=2.4.2*) - Es wurde das Problem behoben, dass die E-Mail-Benachrichtigungskonfiguration auf Store-Ansichtsebene nicht funktioniert.
* **MDVA-36138** (*für Adobe Commerce ^2.3.2*) - Behebt das Problem, dass der Versandpreis nicht angepasst wird und der vollständige Versandpreis Kunden angezeigt wird, wenn nicht alle Artikel im Warenkorb für die Regel für den kostenlosen Warenkorb qualifiziert sind.
* **MDVA-36424** (*für Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 || >=2.0.0 &lt;2.2.0*) - Behebt das Problem, dass an Page Builder-Elemente angehängte Medienbilder verschwinden, wenn der Inhalt wiederholt bearbeitet wird, wenn die Backend-Basis-URL sich von der Storefront-Basis-URL unterscheidet.
* **MDVA-35984** (*für Adobe Commerce ^2.4.0*) - Behebt das Problem mit falscher Produktmenge und verkäuflicher Menge, nachdem mehrere gleichzeitige Sendungen für dasselbe Produkt erstellt wurden.

## v1.0.20 {#v1-0-20}

* **MDVA-36170** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Damit wird das Problem behoben, bei dem die GraphQL-Abfrage nicht mithilfe des Kategorie-Cache-Tags zwischengespeichert wird.
* **MDVA-33168** (*für Adobe Commerce >=2.3.3 &lt;2.4.2*) - Behebt das Problem beim Aktualisieren eines Produktattributs über die API. Alle anderen Attribute ändern sich in einen leeren Wert.
* **MDVA-19640** (*für Adobe Commerce >=2.3.0*) - Es wurde das Problem behoben, dass [!DNL Advanced Reporting] keine Daten anzeigt.
* **MDVA-11189** (*für Adobe Commerce >=2.3.0 &lt;2.3.5*) - Behebt das Problem, wenn nach dem Import einer CSV-Datei zum Aktualisieren des Produktbestands Zeilen aus der Tabelle `cataloginventory_stock` gelöscht werden.
* **MDVA-26639** (*für Adobe Commerce >=2.3.3-p1 &lt;2.3.6*) - Es wurde das Problem behoben, bei dem bei der Erstellung einer neuen E-Mail-Vorlage für Auftragsbestätigungen die Bestellelemente in der Auftrags-E-Mail fehlen.
* **MDVA-15546** (*für Adobe Commerce >=2.3.0*) - Es wird das Problem behoben, dass nach dem Erstellen einer Bestellung ein *Spaltenentitäts-ID-Fehler, bei dem die -Klausel mehrdeutig ist,* im Ausnahmeprotokoll angezeigt wird.
* **MDVA-21095** (*für Adobe Commerce >=2.3.0 &lt;2.3.5*) - Behebt das Problem, wenn eine Abfrage `INSERT INTO search_tmp` nach der Aktualisierung des Massenattributs nicht beendet wird.
* **MDVA-23845** (*für Adobe Commerce >=2.3.2-p2 &lt;2.3.5*) - Es wurde das Problem behoben, dass E-Mail-Vorlagen nach aktivierter JavaScript-Minimierung nicht in der Vorschau angezeigt werden können.
* **MDVA-22026** (*für Adobe Commerce >=2.3.2 &lt;2.3.4*) - Es wurde ein Problem behoben, bei dem der Import von Produkten aus CSV-Dateien, einschließlich Bildern von externen URLs, fehlschlug.
* **MDVA-22383** (*für Adobe Commerce >=2.3.0 &lt;2.3.4*) - Es wurde das Problem behoben, dass das Speichern eines Produkts viel Zeit in Anspruch nimmt und die Seite beschädigt wurde.
* **MC-41359** (*für Adobe Commerce >=2.3.6-p1 &lt;2.3.7, >=2.4.2 &lt;2.4.3*) - Behebt das Problem der falschen SameSite-Cookie-Parametereinstellungen.

## v1.0.19 {#v1-0-19}

* **MDVA-33614** (*für Adobe Commerce 2.4.1*) - Es wurde das Problem behoben, bei dem Page Builder den folgenden Fehler ausgibt: *Beim Initiieren von Page Builder ist ein Fehler aufgetreten. Wenden Sie sich an Ihren Ansprechpartner beim technischen Support.*
* **MDVA-35356** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem mit der falschen Rückgabe von Filialguthaben nach teilweise fakturierter Stornierung der Bestellung.
* **MDVA-33289** (*für Adobe Commerce >=2.4.0 &lt;2.4.3*) - Es wurde das Problem behoben, dass während des Checkouts in der Rechnungsadressen-Benutzeroberfläche unformatierter JavaScript-Code angezeigt wird, wenn [!DNL Google Tag Manager] aktiviert ist.
* **MDVA-35982** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem Admin-Benutzer, die auf eine bestimmte Website beschränkt sind, keine Sendung für die auf derselben Website aufgegebene Bestellung erstellen können.
* **MDVA-35155** (*für Adobe Commerce >=2.3.0 &lt;2.3.6*) - Behebt das Problem, dass es nicht möglich ist, ein Bundle-Produkt zu kaufen, wenn der Optionstitel geändert wurde.
* **MDVA-35910** (*für Adobe Commerce >=2.4.1 &lt;2.4.3*) - Es wurde das Problem behoben, dass nach der Deaktivierung der Funktion „Als Kunde anmelden“ kein neues Kundenkonto erstellt werden kann.
* **MDVA-34474** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem beim Hinzufügen eines Produkts zur Anforderungsliste mithilfe der -API.
* **MDVA-34591** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem mit einer falschen Warenkorb-Regel-Rabattberechnung für *Maximaler Mengenrabatt wird auf* und *Rabatt-Mengenschritt (Kaufen X)* angewendet.
* **MDVA-33704** (*für Adobe Commerce >=2.4.0 &lt;2.4.3*) - Behebt das Problem, dass die Versandoption *In-Store-Abholung* nicht angezeigt wird, obwohl sie so konfiguriert ist, dass sie verfügbar ist.
* **MDVA-34928** (*für Adobe Commerce >=2.3.5 &lt;2.3.5-p2*) - Behebt das Problem, dass der Seitenlader auf unbestimmte Zeit angezeigt wird, nachdem das Speicherguthaben aus der Zahlung entfernt wurde.
* **MDVA-35254** (*für Adobe Commerce >=2.3.1 &lt;2.4.3*) - Behebt die Probleme mit CAPTCHA während des Checkouts.
* **MDVA-35569** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Es wurde das Problem behoben, dass das Feld *Feste Produktsteuern* in der GraphQL-Antwort nicht ausgefüllt wird, wenn der Status angegeben ist.
* **MDVA-35847** (*für Adobe Commerce >=2.4.1 &lt;2.4.3*) - Behebt das B2B-Problem, bei dem das Formular „Firmenbenutzer“ beschädigt wird, wenn ein benutzerdefiniertes Kundenattribut verwendet wird.
* **MDVA-31307** (*für Adobe Commerce >=2.4.0 &lt;2.4.2*) - Behebt das Problem, dass in bestimmten Kategorien aufgrund von Problemen mit der Dynamic CSP-Whitelist für zwischengespeicherte Blöcke *Speicherfehler* auftreten.

## v1.0.18 {#v1-0-18}

* **MDVA-32655** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt den falschen *Status der laufenden* Nachricht für Verbraucher `quoteItemCleaner` auf die richtige *vollständige* Nachricht, nachdem mehrere Produkte gelöscht wurden.
* **MDVA-34102** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Legt fest, dass die Anzahl der standardmäßigen Lagerbestände für deaktivierte Produkte auf den Produktraster- und Produktseiten im Admin-Bereich bei Null liegt.
* **MDVA-35286** (*für Adobe Commerce >=2.4.0 &lt;2.4.2*) - Behebt das Problem, dass ein Fehler auftritt, wenn ein Kunde gebündelte Produkte im Warenkorb hat und vom Checkout mit mehreren Adressen zum Checkout mit einer Seite wechselt.
* **MDVA-35312** (*für Adobe Commerce >=2.4.1-p1 &lt;2.4.2*) - Fehlerbehebung des Antwort-Codes 500 bei einer leeren GraphQL-Anfrage.
* **MDVA-34189** (*für Adobe Commerce >=2.3.4 &lt;2.4.3*) - Behebt 503 First-Byte-Timeout-Fehler bei [!DNL Visual Merchandiser] Abfragen beim Laden der Seite mit der Administratorkategorie.
* **MDVA-34695** (*für Adobe Commerce >=2.3.0 &lt;2.4.1*) - Behebt negative Fehler `children_count` nach dem Löschen von Kategorien.

## v1.0.17 {#v1-0-17}

* **MDVA-34012** (*für Adobe Commerce >=2.3.1 &lt;2.4.3*) - Es wurde das Problem behoben, dass das Kontrollkästchen *Standardwert verwenden* nach Anwendung der geplanten Änderungen deaktiviert wurde. Das Problem tritt auf, wenn die geplanten Änderungen nicht mehr wirksam sind.
* **MDVA-35064** (*für Adobe Commerce >=2.3.3 &lt;2.4.3*) - Es wurde das Problem behoben, dass URL-Neuschreibungen für konfigurierbare Produkte, die über die API erstellt wurden, nicht generiert wurden.
* **MDVA-34943** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Quick Order die zuvor eingegebenen SKUs zwischenspeichert.
* **MDVA-35197** (*für Adobe Commerce >=2.3.5 &lt;2.4.0*) - Behebt das Problem, bei dem beim Hinzufügen zum Warenkorb mit GraphQL ein Fehler auftritt, wenn zuvor hinzugefügte Produkte nicht mehr vorrätig sind.
* **MDVA-34850** (*für Adobe Commerce >=2.3.1 &lt;2.4.0*) - Behebt das Problem, dass die nicht vorrätigen Optionen eines konfigurierbaren Produkts nicht angezeigt werden, anstatt als durchgestrichen angezeigt zu werden.
* **MDVA-34867** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem Werte für ein Bedingungsfeld, das für eine geplante Aktualisierung festgelegt wurde, nicht gespeichert wurden.
* **MDVA-35092** (*für Adobe Commerce >=2.3.5 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem Benutzende aufgrund der veralteten [!DNL Vimeo]-API keine [!DNL Vimeo] Videos hinzufügen können.

## v1.0.16 {#v1-0-16}

* **MDVA-33453** (*für Adobe Commerce >=2.3.6 &lt;2.4.3*) - Es wurde das Problem behoben, dass die Inhaltstyp-Vorschau von Page Builder-Produkten funktioniert, wenn übereinstimmende Produkte unterschiedliche Preise für jede Website haben.
* **MDVA-32634** (*für Adobe Commerce ^2.3.1*) - Es wird das Problem behoben, bei dem `url_path` der Kategorie, die allen Stores zugewiesen ist, nach dem Verschieben der Kategorie in der Hierarchie unverändert bleiben.
* **MDVA-33344** (*für Adobe Commerce ^2.3.0*) - Es wird das Problem behoben, bei dem die hartcodierte ID des Standardattributs der `rma_item`-Entität anstelle des Werts aus der Datenbank verwendet wird.
* **MDVA-34192** (*für Adobe Commerce >=2.3.4 &lt;2.4.3*) - Es wurde das Problem behoben, bei dem das Geburtsdatum des Kunden nicht im Format TT/MM/JJJJ geändert/angegeben werden konnte.
* **MDVA-34847** (*für Adobe Commerce ^2.3.0*) - Korrigiert die Konvertierung des Store-IDs-Typs in Ganzzahlen für SQL-Bedingungen in Admin-Sammlungen für Admin-Benutzer mit benutzerdefinierten Berechtigungen.
* **MDVA-34886** (*für Adobe Commerce ^2.3.2*) - Es wurde das Problem behoben, dass die Suche keine Ergebnisse zurückgibt, wenn das Produktattribut *weight* als durchsuchbar konfiguriert ist.

## v1.0.15 {#v1-0-15}

* **MDVA-33559** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem, dass die Zahlung für [!DNL PayPal Payflow Pro] mit dem Formatierungsfehler der Umleitungsparameterliste fehlschlägt.
* **MDVA-34023** (*für Adobe Commerce >=2.3.0 &lt;2.4.3*) - Behebt das Problem, bei dem der Fehler *Keine solche Entität mit addressId* zufällig im Browser der Besucher angezeigt wird.
* **MDVA-32759** (*für Adobe Commerce >=2.3.1 &lt;2.4.3 mit B2B-Erweiterung*) - Es wurde ein Problem behoben, bei dem freigegebene Kataloge bestehende Preisstufen löschen.
* **MDVA-33482** (*für Adobe Commerce ^2.3.5*) - Es wurde das Problem behoben, dass das Generieren einer Gutschrift für eine Teilrechnung zu einer Steuer für die Gesamtbestellung anstelle von Steuer für diese Teilrechnung führt.
* **MDVA-33393** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt den Fehler *Die angegebene countryId existiert nicht*.
* **MDVA-33632** (*für Adobe Commerce >=2.3.0 &lt;2.3.7*) - Bietet eine Fehlerbehebung, bei der die Ausnahmemeldung *Dieses Produkt ist nicht vorrätig* ist und jetzt einem Administrator angezeigt wird, wenn er versucht, ein nicht vorrätiges Produkt neu zu bestellen.
* **MDVA-34469** (*für Adobe Commerce >=2.4.1 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem GraphQL-Mutationen im Warenkorb eines Kunden bei Verwendung mehrerer Store-Ansichten fehlschlagen.
* **MDVA-33976** (*für Adobe Commerce >=2.3.0 &lt;2.3.7*) - Es wurde das Problem behoben, bei dem das Bundle-Produkt nicht vorrätig in der Storefront angezeigt wird, nachdem die zweite Option aus dem Bundle-Produkt entfernt wurde.
* **MDVA-33894** (*für Adobe Commerce >=2.4.0 &lt;2.4.1 mit B2B-Erweiterung*) - Behebt mehrere Probleme mit der Funktion „Schnellbestellung“, einschließlich des Hinzufügens und Entfernens mehrerer Produkte und der Unterscheidung zwischen Groß- und Kleinschreibung der SKU.
* **MDVA-27664** (*für Adobe Commerce >=2.3.4 &lt;2.3.6*) - Behebt das Problem im Kundenregistrierungsformular, das dazu führt, dass ein Fehler angezeigt wird: *FEHLER - Das Geburtsdatum sollte nicht nach heute liegen.*
* **MDVA-33970** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Behebt das Problem, dass das falsche Währungszeichen in der Gutschrift vorhanden ist, wenn der Umfang des Preisattributs auf „Website“ festgelegt ist.
* **MDVA-33992** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem, dass B2B-Sonderpreise während des Checkouts falsch angezeigt werden.
* **MDVA-34100** (*für Adobe Commerce >=2.3.4 &lt;2.4.2 mit B2B-Erweiterung*) - Es wurde das Problem behoben, dass ein Unternehmenskonto nicht über die Seite „Unternehmensstruktur“ erstellt werden kann.

## v1.0.14 {#v1-0-14}

* **MDVA-31969** (*für Adobe Commerce >=2.3.3 &lt;2.3.5, >=2.4.0 &lt;2.4.2*) - Behebt das Problem mit doppelten Bildern nach dem Produktimport aus einer CSV-Datei.
* **MDVA-33382** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt die Probleme mit der Invalidierung von Indexern nach dem Entfernen von Produkten aus einer Kategorie.
* **MDVA-28511** (*für Adobe Commerce >=2.3.5 &lt;2.3.6*) - Es wurde das Problem behoben, bei dem das Auschecken von [!DNL PayPal] nicht abgeschlossen werden kann, wenn das Feld „Name“ bestimmte Zeichen (z. B. Großbuchstaben mit Akzenten) enthält.
* **MDVA-31519** (*für Adobe Commerce >=2.3.5 &lt;2.3.6*) - Behebt das Problem mit Wartezeitüberschreitungen beim Gast-Checkout, wenn eine Site-weite Verkaufsregel verwendet wird.
* **MDVA-33281** (*für Adobe Commerce >=2.3.4 &lt;2.3.6*) - Es wurde ein Problem behoben, bei dem in `inventory:reservation:list-inconsistencies` ein schwerwiegender Fehler aufgrund eines falschen SKU-Parametertyps auftrat.
* **MDVA-24201** (*für Adobe Commerce >=2.3.0 &lt;2.3.5*) - Es wurde das Problem behoben, dass Preise erst dann die Preisregel für den geplanten Warenkorb widerspiegeln, wenn sie manuell neu indiziert wurden.
* **MDVA-32694** (*für Adobe Commerce >=2.3.0 &lt;2.3.6 || >= 2.4.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass ein Administrator bzw. eine Administratorin ein Produkt nicht zu einem verhandelbaren Angebot hinzufügen kann, wenn es mit einem nicht standardmäßigen Store verbunden ist.
* **MDVA-33516** (*für Adobe Commerce >=2.3.0 &lt;2.3.6*) - Es wurde das Problem behoben, bei dem die Bearbeitung eines Bundle-Produkts in einer Anforderungsliste zu einem Fehler führte.
* **MDVA-33975** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Behebt mehrere Probleme im Zusammenhang mit der Preisberechnung in GraphQL-Anfragen.

## v1.0.13 {#v1-0-13}

* **MDVA-30858** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass [!DNL PayPal] Abrechnungsberichte unter **Berichte** > **Umsatz** > **[!DNL PayPal]** Abrechnung nicht wie erwartet verfügbar waren.
* **MCP-87** (*für Adobe Commerce >=2.3.1 &lt;2.4.2*) - Verbesserte Indexierungszeit für Produkt- und Aktienindizierer der Kategorie für große Profile.
* **MDVA-33106** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem die neu geplanten Produktänderungen nach Ausführung des Cron-`run`-Befehls gelöscht werden.
* **MDVA-19391** (*für Adobe Commerce >=2.3.0 &lt;2.3.5*) - Es wurde das Problem behoben, bei dem `analytics_collect_data` einen Fehler aufgrund von NULL-Beschreibungseinträgen in der Tabelle `catalog_category_entity_text` ausgibt.
* **MDVA-20376** (*für Adobe Commerce >=2.3.2 &lt;2.3.4*) - Behebt das Problem mit der *Keine solche Entität mit customerId = 1* Fehler in `exception.log` für angemeldete Kunden nach der Bestellplatzierung.
* **MDVA-23764** (*für Adobe Commerce >=2.3.2 &lt;2.3.5*) - Behebt den Fehler in `JsFooterPlugin.php`, der sich auf die Anzeige dynamischer Blöcke auswirkt.
* **MDVA-13203** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem der Fehler *Integritätsbeschränkung verletzt search_tmp_ table* nach einer vollständigen Neuindizierung angezeigt wurde.
* **MDVA-23426** (*für Adobe Commerce >=2.3.3 &lt;2.3.5*) - Es wurde das Problem behoben, bei dem von Adobe Commerce gesendete Benachrichtigungs-E-Mails einen leeren Text enthalten, bei dem Inhalte als Anhang hinzugefügt wurden.
* **MDVA-22150** (*für Adobe Commerce >=2.3.1 &lt;2.3.4*) - Behebt das Problem, dass sich Kunden mit einem konfigurierbaren Produkt im Warenkorb und einem angewendeten Coupon nicht anmelden können, wenn dieses konfigurierbare Produkt in Admin deaktiviert ist.
* **MDVA-32545** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass beim Erstellen von Bestellungen vom Administrator keine Rechnungen automatisch versendet wurden.
* **MDVA-32714** (*für Adobe Commerce >=2.3.4 &lt;2.4.1*) - Es wurde das Problem behoben, bei dem der Preis der Kundengruppe in der GraphQL-Produktabfrage nicht funktioniert.

## v1.0.12 {#v1-0-12}

* **MDVA-31399** (*für Adobe Commerce >=2.3.2 &lt;2.4.2*) - Addiert die *Zwischensumme (inkl. Steuer)* Option zu den Preisregelbedingungen.
* **MDVA-31236** (*für Adobe Commerce >=2.4.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Administratoren mit benutzerdefiniertem Ressourcenzugriff keine 2FA einrichten oder sich anmelden konnten.
* **MDVA-30845** (*für Adobe Commerce >=2.3.5 &lt;2.3.7*) - Behebt das Problem, dass *Für diese Bestellung derzeit leider keine Angebote verfügbar sind*, wenn keine Verbindung zu UPS XML/USPS/DHL hergestellt werden kann und keine andere Versandmethode verfügbar ist.
* **MDVA-32133** (*für Adobe Commerce >=2.4.0 &lt;2.4.1*) - Es wurde das Problem behoben, dass Media Gallery in bestimmten Fällen nicht aus Page Builder geladen wird.
* **MDVA-12304** (*für Adobe Commerce >=2.3.0*) - Erhöht die maximale Anzahl von Cookies von 50 auf 200.
* **MDVA-32632** (*für Adobe Commerce >=2.3.2 &lt;2.3.5*) - Es wurde das Problem behoben, bei dem Bestellungen im Zahlungssystem, aber nicht in Adobe Commerce angezeigt wurden.
* **MDVA-32449** (*für Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || >=2.4.1 &lt;2.4.2 mit B2B-Erweiterung*) - Behebt das Problem, dass der Auftragsverlauf sehr langsam oder gar nicht geladen wird.
* **MDVA-32739** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Fehlerkorrektur - Durch die Aktivierung asynchroner E-Mail-Benachrichtigungen werden alte Verkaufs-E-Mails gesendet.

## v1.0.11 {#v1-0-11}

* **MC-38509** (*für Adobe Commerce 2.3.6, 2.4.1*) - Es wurde das Problem behoben, dass die Schaltfläche *Konto erstellen* nach der Korrektur ungültiger Daten im Formular *Neues Kundenkonto erstellen* deaktiviert blieb.
* **MDVA-31006** (*für Adobe Commerce 2.3.0, 2.3.1*) - Es wurde ein Problem behoben, bei dem duplizierte Bestellungen nach der Bestellung mit der Zahlungsmethode [!DNL Paypal Express] angezeigt wurden.
* **MDVA-25602** (*für Adobe Commerce 2.3.0*) - Behebt das Problem mit der [!DNL PayPal Payflow Pro] Zahlungsmethode und behandelt Cookies im Chrome 80-Browser und der API-Umleitung zur Kundenanmeldeseite standardmäßig als `SameSite=Lax`.

## v1.0.10 {#v1-0-10}

Kleinere Fehlerbehebungen für Patch-Versionen

## v1.0.9 {#v1-0-9}

* **MDVA-31363** (*für Adobe Commerce >=2.3.2 &lt;2.4.2*) - Behebt das Problem, dass die Warenkorb-Preisregel mit Coupon nicht über GraphQL gilt, wenn *Festbetrag-Rabatt für die Aktion „Gesamter Warenkorb“* verwendet wird.
* **MDVA-30889** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem, dass nach der Fakturierung eines Bundles mit virtuellen und einfachen Produkten als Optionen ein Fehler auftritt.
* **MDVA-31791** (*für Adobe Commerce >=2.3.4 &lt;2.3.5*) - Verbessert die Leistung der Produktseite, wenn Zielgruppenregeln oder verknüpfte Produkte verwendet werden.
* **MDVA-31168** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem, dass die CSV-Datei des Produktexports nicht angezeigt wird und ein Fehler bei der Speicherzuweisung vorliegt.
* **MDVA-32313** (*für Adobe Commerce >=2.3.0 &lt;2.3.4*) - Es wurde das Problem behoben, bei dem konfigurierbare Produkte mit falschen Konfigurationsoptionen auf die Wunschliste gesetzt werden konnten.
* **MDVA-31759** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass Produkte beim CSV-Import nicht mit *Dropdown*- und *textarea*-Attributwerten aktualisiert wurden.
* **MDVA-32012** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass Postleitzahlen in Korea und Argentinien nicht validiert werden können.
* **MDVA-31640** (*für Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Es wurde das Problem behoben, dass ein Sonderpreis nicht über die REST-API aktualisiert werden kann.
* **MDVA-28651** (*für Adobe Commerce >=2.3.0 &lt;2.3.6 || >2.4.0 mit B2B-Erweiterung*) - Behebt das Problem, dass beim Laden von verhandelbaren Angeboten über die REST-API Leistungsprobleme auftreten.

## v1.0.8 {#v1-0-8}

* **MDVA-31242** (*für Adobe Commerce >=2.3.0 &lt;2.4.1 mit B2B-Erweiterung*) - Es wurde das Problem behoben, bei dem im Credit-Memo-Raster ein falsches Währungszeichen angezeigt wird.
* **MDVA-31295** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Belohnungspunkte nicht berechnet wurden, wenn eine Teilbestellung abgeschlossen und Artikel besteuert wurden.
* **MDVA-30112** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Behebt das Problem, dass Adobe Commerce Bestellungen mit dem Status *Ausstehend* als Inkonsistenzen betrachtet, wenn die Anzahl der Bestellungen den Wert *Bunch-Size* überschreitet.
* **MDVA-31150** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem, dass die Guthaben auf Geschäfts-, Kredit- und Geschenkkarten vom Aufruf der GET Invoice REST-API nicht zurückgegeben werden, wenn die Rechnung durch den REST-API-Aufruf gebucht und die Bestellung teilweise von Geschäfts-, Kredit- und Geschenkkartenkonten bezahlt wurde.
* **MDVA-30963** (*für Adobe Commerce >=2.3.2 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Produktfilterergebnisse so eingestellt wurden, dass sie nur Werte enthalten, die für *Alle Store-Ansichten* im Admin-Bereich angegeben sind, und Produkte mit Werten enthalten, die auf der Store-Ansichtsebene überschrieben wurden.
* **MDVA-29954** (*für Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || 2.4.2 mit B2B-Erweiterung*) - Es wurde das Problem behoben, bei dem die E-Mails *Neue Unternehmensregistrierungsanfrage* und *Sie wurden mit einer Firma verknüpft* von der falschen Adresse gesendet werden.
* **MDVA-28357** (*für Adobe Commerce >=2.3.2 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Ersetzt den Standard-Analyzer durch einen benutzerdefinierten Analyzer mit einem Keyword-Tokenizer für das SKU-Feld im [!DNL ElasticSearch]-Index, damit Platzhaltersuchabfragen mit SKUs funktionieren, die einen Bindestrich (“-„) enthalten.

## v1.0.7 {#v1-0-7}

* **MDVA-30972** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem der benutzerdefinierte Bestellstatus nach der Erstellung eines Teils des Versands mit der Web-API in *Verarbeitung* geändert wurde.
* **MDVA-30428** (*für Adobe Commerce >=2.3.4 &lt;2.3.5*) - Es wurde das Problem behoben, dass Kunden kein Produkt auf die Wunschliste setzen können, wenn dieses Produkt einer benutzerdefinierten Inventarquelle zugewiesen ist.
* **MDVA-30594** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, dass eine Bestellung mit mehreren Adressen beim Auschecken nicht gespeichert werden konnte, wenn FPT konfiguriert war.
* **MDVA-29148** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem beim Erstellen eines Produkts über einen API-Aufruf. Das benutzerdefinierte Produktattribut vom Typ `\Magento\Eav\Model\Entity\Attribute\Backend\ArrayBackend` (wie Multiselect) verwendet nicht seinen Standardwert, wenn in der Payload kein Wert angegeben wurde.
* **MDVA-30837** (*für Adobe Commerce >=2.3.1 &lt;2.3.5*) - hat eine Konfigurationseinstellung hinzugefügt *Steuer auf Betrag einbeziehen: Ja/Nein* in der Konfiguration der kostenlosen Versandmethode. Wenn *Steuer in Betrag einbeziehen* auf *Ja* gesetzt ist, wird der Mindestauftragsbetrag als Zwischensumme + Steuer berechnet. Wenn *Steuer in Betrag einbeziehen* auf *Nein* gesetzt ist, wird der Mindestauftragsbetrag als Zwischensumme berechnet
* **MDVA-25028** (*für Adobe Commerce >=2.3.2 &lt;2.3.3 || >=2.3.5 &lt;2.3.6*) - Behebt das Problem, wenn Bestellungen, die mit [!DNL PayPal Payflow Pro] aufgegeben werden, nicht auf den Status „Verdächtiger Betrug“ gesetzt werden, wenn Betrugsfilter ausgelöst werden.
* **MDVA-31224** (*für Adobe Commerce >=2.3.3 &lt;2.3.5*) - Verbessert die Leistung des `catalog_product_price`-Neuindizierungsvorgangs für Bundle-Produkte.
* **MDVA-31321** (*für Adobe Commerce >=2.3.2 &lt;2.3.5*) - Behebt eine leere Seite (Fehler), wenn *Alle anzeigen* ausgewählt ist. [!DNL Elasticsearch] gibt eine große Liste von Produkt-IDs zurück. In diesem Szenario wird die ORDER BY-Klausel in ein falsches SQL-Format konvertiert.
* **MDVA-30815** (*für Adobe Commerce >=2.3.2 &lt;2.3.4*) - Behebt das Problem, dass Adobe Commerce eine leere Seite anzeigt, wenn Sie ändern, wie viele Suchergebnisse auf der Suchergebnisseite angezeigt werden sollen. [!DNL Elasticsearch] zeigt jetzt die Ergebnisse von Kategorieseiten korrekt an, wenn Sie die Anzahl der pro Seite angezeigten Suchergebnisse ändern.
* **MDVA-30782** (*für Adobe Commerce >=2.3.5 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem der dynamische Block unabhängig von der Warenkorbregel angezeigt wird.
* **MDVA-31021** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem, dass in `module-catalog-import-export/Model/Import/Product/Option.php` Leistungsprobleme auftritt. Wenn in der Tabelle `catalog_product_option` mehr als ~100.000 Datensätze vorhanden sind, dauert die Validierung einer neuen CSV mit einem einzelnen Produkt weniger als 10 Sekunden.
* **MDVA-31007** (*für Adobe Commerce >=2.4.0 &lt;2.4.1*) - Behebt das Problem, dass benutzerdefinierte Adressattribute auf der Seite mit den Bestelldetails im Bereich Mein Konto und im Backend nicht korrekt angezeigt werden.
* **MDVA-29389** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das Problem mit Advanced Reporting, bei dem der `analytics_collect_data` cronjob aussagt: *Port muss im Host-Parameter konfiguriert werden (z. B. localhost:3306)*.
* **MDVA-31343** (*für Adobe Commerce >=2.3.4 &lt;2.3.6*) - Behebt das Problem mit der entfernten Hauptteilklasse `page-layout-category-full-width`, wenn eine Kategorie geplant ist.
* **MDVA-30945** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem beim Aktualisieren des Warenkorbs `Call to a member function getValue() on null in module-configurable-product CartItemProcessor.php` eine Fehlermeldung mit dem Status „Schwerwiegend“ angezeigt wurde.

## v1.0.6 {#v1-0-6}

* **MDVA-28993** (*für Adobe Commerce >=2.3.4 &lt;2.4.0*) - implementiert die *Mindest-Übereinstimmung mit der*-Funktionalität und die Teilsuche nach der [!DNL Elasticsearch]-Engine. Löst Probleme mit Bindestrichen in Suchanfragen.
* **MDVA-30102** (*für Adobe Commerce >=2.3.2 &lt;=2.4.0*) - Behebt das Problem, dass der Redis-Cache schnell anwächst, da Layout-Caches keine TTL haben.
* **MDVA-30599** (*für Adobe Commerce >=2.3.4 &lt;=2.4.0*) - Es wurde das Problem behoben, bei dem mit der -API erstellte Gastzitate fälschlicherweise als Anführungszeichen für angemeldete Kunden markiert wurden.
* **MDVA-29446** (*für Adobe Commerce >=2.3.3 &lt;=2.4.0*) - Es wurde das Problem behoben, bei dem der Preis der nicht anwendbaren Versandmethode während des Checkouts als Null angezeigt wurde.
* **MDVA-30357** (*für Adobe Commerce >=2.3.2 &lt;=2.4.0*) - Es wurde das Problem behoben, dass beim Generieren einer Sitemap durch Cron falsche Bild-URLs erstellt wurden.
* **MDVA-30565** (*für Adobe Commerce >=2.3.2 &lt;=2.3.3-p1*) - Behebt das Problem, dass *keine solche Entität mit cartid = 0*-Fehler für einen Gastkunden beim Checkout der Storefront angezeigt wird, wenn der persistente Warenkorb aktiviert ist.
* **MDVA-29787** (*für Adobe Commerce >=2.3.0 &lt;=2.4.0*) - Es wurde das Problem behoben, dass die Zielregel für zugehörige Produkte nicht funktioniert, wenn *eine der*-Bedingungen zum Definieren der anzuzeigenden Produkte verwendet wird.
* **MDVA-30977** (*für Adobe Commerce >=2.3.4 &lt;=2.3.5-p2*) - Behebt das Problem, dass nach der Neuindizierung zufällige Produkte in den Kategorien fehlen.
* **MDVA-28202** (*für Adobe Commerce >=2.3.4 &lt;=2.4.2*) - Es wurde das Problem behoben, bei dem die mehrschichtige Navigation konfigurierbare Produkte bei Verwendung von MSI nicht korrekt filtert.
* **MDVA-28300** (*für Adobe Commerce >=2.3.0 &lt;2.3.6*) - Es wurde das Problem behoben, bei dem die GQL-Anfrage die Preisänderungen aus den Katalogpreisregeln nicht widerspiegelt.
* **MDVA-31006** (*für Adobe Commerce >=2.3.2 &lt;=2.4.2*) - Es wurde das Problem behoben, bei dem duplizierte Bestellungen nach der Bestellung mit [!DNL Paypal Express] Payment angezeigt wurden.

## v1.0.5 {#v1-0-5}

* **MDVA-30841** (*für Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Behebt das Problem mit der mehrschichtigen Navigation, bei der der Wert *No* für boolesche Produkteigenschaften nicht in die mehrschichtige Navigation aufgenommen wurde, wenn [!DNL Elasticsearch] als Suchmaschine verwendet wurde.
* **MDVA-28191** (*für Adobe Commerce >=2.3.3 &lt;2.4.2*) - Es wurde das Problem behoben, dass bei der Auftragserstellung über den Administrator keine Zahlungsmethoden geladen wurden.
* **MDVA-29959** (*für Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 mit B2B-Erweiterung*) - Es wurde das Problem behoben, bei dem ein eingeschränkter Admin-Benutzer mit der Berechtigung *Unternehmen* kein Unternehmenskonto löschen darf.
* **MDVA-30265** (*für Adobe Commerce >=2.3.3 &lt;2.4.2*) - Es wurde das Problem behoben, dass der Link zur Sendungsverfolgung nach der Rechnungserstellung nicht mehr funktioniert.
* **MDVA-28409** (*für Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Behebt das Problem, dass der `sales_clean_quotes` Cron-Auftrag mit dem Fehler *Nicht genügend Arbeitsspeicher* fehlschlägt, wenn die Anzahl der abgelaufenen Anführungszeichen in der Datenbank riesig ist.
* **MDVA-30593** (*für Adobe Commerce >=2.3.0 &lt;2.3.4*) - Es wurde das Problem behoben, dass Anführungszeichen, die gemäß der Einstellung für die Angebotslebensdauer abgelaufen sind, nicht bereinigt wurden.
* **MDVA-30107** (*für Adobe Commerce >=2.3.0 &lt;2.3.6*) - Es wurde das Problem behoben, dass der Store-Umschalter nicht wie erwartet funktioniert, wenn verschiedene Basis-URLs für Store-Ansichten verwendet werden.
* **MDVA-28763** (*für Adobe Commerce >=2.3.2 &lt;2.3.4*) - Es wurde das Problem behoben, dass das Produktbild nach der mehrmaligen Aktualisierung der Produktinformationen mit der REST-API dupliziert wurde.
* **MDVA-30284** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem der Katalogsuch-Indexer aufgrund des folgenden *[!DNL Elasticsearch]-Fehlers fehlschlägt: Die Höchstzahl der Indexfelder wurde überschritten.*
* **MDVA-29042** (*für Adobe Commerce >=2.3.3 &lt;=2.3.4-p2 mit B2B-Erweiterung*) - Es wurde das Problem behoben, bei dem Katalogberechtigungen nach dem Hinzufügen eines neuen Produkts zum freigegebenen Katalog automatisch in *Zulassen* geändert wurden.
* **MDVA-30428** (*für Adobe Commerce >=2.3.3 &lt;2.4.2*) - Es wurde das Problem behoben, dass Kunden kein Produkt auf die Wunschliste setzen können, wenn dieses Produkt einer benutzerdefinierten Inventarquelle zugewiesen ist.
* **MDVA-28661** (*für Adobe Commerce >=2.3.0 &lt;2.4.2 mit B2B-Erweiterung*) - Es wurde das Problem behoben, bei dem nach einer Änderung des Unternehmensadministrators im Abschnitt „Unternehmenskonto für Firmenbenutzer“ ein Fehler ausgegeben wurde.

## v1.0.4 {#v1-0-4}

* **MDVA-30195** (*für Adobe Commerce 2.3.1 - 2.3.4-p2*) - Es wurde das Problem behoben, dass Cron-Aufträge fehlschlagen, wenn der Datenbankname zu lang ist, was dazu führte, dass Kategorien im Frontend nicht aktualisiert wurden.
* **MDVA-30106** (*für Adobe Commerce ^2.3.0*) - Es wurde ein Problem behoben, bei dem Zahlungen während des Checkouts nicht mit *Fehler vom Typ &#39;Length&#39; mit null* gelesen wurden.
* **MDVA-28656** (*für Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.2*) - Behebt das Problem, dass sich der Auftragsstatus in *Geschlossen* anstelle von Abgeschlossen ändert, wenn eine Bestellung ohne erforderliche Zahlungsinformationen (z. B. mit 100 % Rabatt) aufgegeben und eine Rechnung für die Bestellung erstellt wurde.
* **MDVA-30209** (*für Adobe Commerce 2.3.0 - 2.3.3-p1*) - Es wurde das Problem behoben, bei dem die Kundengruppe in den Standardwert geändert wurde, wenn Kunden ihre Kontoinformationen aktualisiert hatten.
* **MDVA-30123** (*für Adobe Commerce >=2.3.4 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Attributoptionenbeschriftungen für GraphQL-Abfragen nicht korrekt übersetzt wurden.
* **MDVA-29996** (*für Adobe Commerce >=2.3.3 &lt;2.4.2*) - Es wurde das Problem behoben, dass nach der Aktivierung der Kategorienberechtigung die Kategorieseite nicht vom vollständigen Seiten-Cache zwischengespeichert wird.
* **MDVA-30164** (*für Adobe Commerce >=2.3.1 &lt;2.4.2*) - Es wurde das Problem behoben, bei dem Kundendatensätze nicht aus dem Raster „Kunden“ exportiert werden können, wenn benutzerdefinierte Kundenattribute vorhanden sind.
* **MDVA-30444** (*für Adobe Commerce >=2.3.0 &lt;2.4.1*) - Es wurde das Problem behoben, dass bei Bestellungen, die mit GraphQL aufgegeben wurden, keine Bestätigungs-E-Mail gesendet wurde.
* **MDVA-30490** (*für Adobe Commerce 2.3.4 - 2.3.5-p2*) - Es wurde das Problem behoben, bei dem der Produktvergleich die Fehlerseite „500“ ausgibt, wenn eines der Produkte eine leere Kurzbeschreibung enthält.
* **MDVA-30232** (*für Adobe Commerce >=2.3.1 &lt;2.4.1*) - Behebt das Problem, dass eine Neubestellung nicht möglich ist, wenn die Originalbestellung eine Geschenkkarte enthält.
* **MDVA-29965** (*für Adobe Commerce >=2.3.3 &lt;2.4.0*) - Es wurde das Problem behoben, bei dem Kunden beim Hinzufügen eines Produkts zum Warenkorb den Fehler „Ungültiger Formularschlüssel“ erhalten.
* **MDVA-30008** (*für Adobe Commerce >=2.3.0 &lt;2.4.2*) - Behebt das B2B-Problem, bei dem es nicht möglich ist, Bestellungen über die Admin-API für ein Produkt zu platzieren, das sich in einem öffentlichen Katalog befindet.
* **MDVA-22469** (*für Adobe Commerce 2.3.2-p2 - 2.3.3-p1*) - Es wurde das Problem behoben, dass Page Builder nach dem Upgrade auf Adobe Commerce 2.3.3 im Admin-Bedienfeld nicht funktioniert und einige JS- und CSS-Dateien nicht geladen werden.
* **MC-35984** (*für Adobe Commerce >=2.4.0 &lt;2.4.1*) - Behebt das Problem, dass Händler nach dem Erstellen eines Versandtitels für eine Rücksendeautorisierung von Waren nicht mit Seitenelementen auf der Rückgabeseite interagieren konnten.

## v1.0.3 {#v1-0-3}

* **MDVA-25602** (*für Adobe Commerce 2.3.0 - 2.3.4*) - Behebt das Problem mit der [!DNL PayPal Payflow Pro]-Zahlungsmethode und der standardmäßigen Behandlung von Cookies als `SameSite=Lax` im Chrome 80-Browser und API-Antwortumleitung zur Kundenanmeldeseite.
* **MDVA-26694** (*für Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0*) - Behebt das Problem, dass Produkt- und Katalog-Caches täglich ablaufen, obwohl sie planmäßig anders ablaufen.
* **MDVA-27825** (*für Adobe Commerce >=2.3.0 &lt;2.4.1*) - Es wurde das Problem behoben, bei dem der Export großer Datenmengen aufgrund von Speicherleck fehlschlug.
* **MDVA-29085** (*für Adobe Commerce >=2.3.0 &lt;=2.3.5-p1*) - Behebt das B2B-Problem, bei dem keine erforderlichen neuen Unternehmens-E-Mails gesendet werden, wenn ein Unternehmen durch eine API erstellt wird.
* **MDVA-29344** (*für Adobe Commerce >=2.3.5 &lt;=2.4.0-p1*) - Es wurde das Problem behoben, dass Page Builder nach dem Kopieren von Text aus einem Kopfzeilenelement in ein Textelement hängen bleibt.
* **MDVA-29835** (*für Adobe Commerce >2.3.1 &lt;2.4.2*) - Es wurde das Problem behoben, dass bei Geschenkkartenbestellungen zwei Codes anstelle eines Codes enthalten waren.
* **MDVA-30052** (*für Adobe Commerce >=2.3.2-p2 &lt;2.3.5*) - Es wurde das Problem behoben, dass der private Inhalt (lokaler Speicher) nicht korrekt ausgefüllt wurde, was zu Leistungsproblemen führte.
* **MDVA-30131** (*für Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Behebt das Problem mit der mehrschichtigen Navigation, bei der der Wert *No* für boolesche Produkteigenschaften nicht in die mehrschichtige Navigation aufgenommen wurde, wenn [!DNL Elasticsearch] als Suchmaschine verwendet wurde.
* **MDVA-35514** (*für Adobe Commerce >=2.4.0 &lt;2.4.1*) - Behebt das Problem beim Erstellen einer Versandkennzeichnung und beim Hinzufügen bestellter Produkte zu einem Paket im modalen Fenster Pakete erstellen .
