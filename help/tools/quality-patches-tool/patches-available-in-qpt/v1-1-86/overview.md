---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.86 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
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
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.86

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.86 verfügbaren Patches behoben wurden.

QPT v1.1.86 enthält die folgenden Patches:

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**: Es wird das Problem behoben, dass beim Aktualisieren der Seite beim Erstellen einer Bestellung in Admin dieselbe SKU mehrmals hinzugefügt wird.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**: Es wurde ein Problem behoben, bei dem das Anzeigen oder Bearbeiten von **[!UICONTROL Category Permissions]** für eine Kategorie mit vielen Berechtigungen dazu führen kann, dass der Browser nicht mehr reagiert.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**: Es wurde ein Problem behoben, bei dem beim Anzeigen oder Speichern einer RMA in der Admin-Liste die RMA-Nummer im Bericht **[!UICONTROL Action Logs]** nicht angezeigt wurde.
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**: Es wurde ein Problem behoben, bei dem [!DNL GraphQL] Abfragen für Bundle-Produkte globale Preise für Bundle-Optionen anstelle von Website-spezifischen Preisen zurückgeben, wenn **[!UICONTROL Catalog Price Scope]** auf **[!UICONTROL Website]** gesetzt war.
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**: Es wurde das Problem behoben, dass das Laden von Seiten erheblich langsamer war, wenn eine `MAGENTO_DC_*`-Umgebungsvariable festgelegt wurde.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**: Es wird ein Problem behoben, bei dem die Nachricht Nicht verfügbar auf Lager nicht immer auf der Produktseite angezeigt wird, wenn der Warenkorb des Käufers bereits die volle verfügbare Menge enthält.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: Es wurde das Problem behoben, dass eine Kategorie-Merchandising-Regel UND-Bedingungen nicht mit einer Bedingung kombinieren kann, die einem von mehreren Werten entspricht.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**: Es wird ein Problem behoben, bei dem das Entfernen eines in einem Bundle enthaltenen Produkts aus dem freigegebenen Katalog eines Unternehmens das Bundle-Produkt im Warenkorb lässt und einen Fehler im Warenkorb und während des Checkouts verursacht.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: Behebt das Problem, dass die Vorschau von [!DNL Page Builder] nicht gerendert wird, wenn der Cache von **[!UICONTROL Translations]** deaktiviert ist.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**: Es wurde ein Problem behoben, bei dem ein Admin-Benutzer, der auf bestimmte Websites beschränkt ist, keine Kunden löschen kann, wenn ein Kunde auf einer anderen Website dieselbe ID wie der Admin-Benutzer hat.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: Es wurde das Problem behoben, dass E-Commerce-Ereignisse, die über Google Tag Manager an Google Analytics 4 gesendet wurden, das Universal Analytics-Format verwenden und mehrere Checkout-Ereignisse auslassen.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: Es wurde ein Problem behoben, bei dem beim Verschieben einer Kategorie in der Kategoriestruktur der Fehler „Es gab einen Fehler beim Verschieben einer Kategorie“ angezeigt wurde oder es mehrere Minuten dauert, bis der Vorgang abgeschlossen ist, wenn der Store viele URL-Neuschreibungen aufweist.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: Es wird das Problem behoben, dass bestimmte REST-API-Anfragen in eine Endlosschleife geraten, wenn der Cache für EAV-Typen und -Attribute deaktiviert ist.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: Es wird das Problem behoben, dass beim Wechsel von **[!UICONTROL In-Store Delivery]** zu einer anderen Versandmethode die verknüpfte Speicheradresse nicht aus dem Warenkorb gelöscht wird.
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**: Es wurde ein Problem behoben, bei dem Produkte, die zu einer Anforderungsliste hinzugefügt wurden, erst dann angezeigt wurden, wenn ein Kunde die Liste öffnet, bis der Cache gelöscht wurde.
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**: Es wurde ein Problem behoben, bei dem der **[!UICONTROL Catalog Product Permissions]**-Indexer erheblich länger dauert, wenn **[!UICONTROL Quick Order]** in Installationen mit vielen Stores und Kundengruppen aktiviert ist.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: Es wurde das Problem behoben, dass Admin-Benutzer ohne die Berechtigung **[!UICONTROL Edit Product Status]** beim Öffnen der Seite **[!UICONTROL Add Product]** in PHP 8.5 den Fehler *null als Array-Offset* als veraltet ansehen.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**: Es wird ein Problem behoben, bei dem ein neu registrierter Kunde, der dieselbe Adresse für den Versand und die Rechnungsstellung bei seiner ersten Bestellung verwendet, diese Adresse während seines nächsten Checkouts zweimal aufgeführt sieht.
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**: Es wird das Problem behoben, dass das Erstellen eines konfigurierbaren Produkts fehlschlägt, wenn **[!UICONTROL Enable Frontend Resize]** auf **[!UICONTROL No]** gesetzt ist.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: Es wurde das Problem behoben, dass Kundinnen und Kunden beim Anmelden auf einen Fehler stoßen, während **[!UICONTROL Category Permissions]** aktiviert ist.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**: Es wurde ein Problem behoben, bei dem die Verarbeitung von Produktimporten den Fehler auslöst *Warnung: Nicht definierter Array-Schlüssel „apply_to“*, wenn viele Produktimportvorgänge erstellt wurden.
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**: Behebt das Problem, dass die parallele Neuindizierung von Produktpreisen mit dem Fehler `Fail in child process` fehlschlägt, wenn sie nach dem Indexer **[!UICONTROL Inventory]** im selben Prozess ausgeführt wird.
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**: Es wurde das Problem behoben, dass Admin-Benutzer mit schreibgeschütztem Zugriff auf Warenkorbpreisregeln Gutscheincodes generieren oder löschen können.
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**: Es wurde ein Problem behoben, bei dem das Aktualisieren eines Kundensegments mit einer **[!UICONTROL Total Number of Orders]**-Bedingung, die den **[!UICONTROL is not]**-Operator und den Wert von einem oder mehreren verwendet, mit dem Fehler *Unbekannter Operator* fehlschlug.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**: Es wird das Problem behoben, dass Kundinnen und Kunden doppelte E-Mails zur Bestellbestätigung für dieselbe Bestellung erhalten.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
