---
title: 'Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.82'
description: Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.82 verfügbaren Patches behoben wurden.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-07-24T20:44:59.025Z'
TQID: 'https://experienceleague.adobe.com/Qoz-3w1ddXeHyDsyfsM0gD1kwi-Z6dc-C6P9Q-nYrUo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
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
source-wordcount: '489'
ht-degree: 0%
---
# Übersicht: [!DNL Quality Patches Tool] (QPT) v1.1.82

Dieser Unterabschnitt enthält eine detaillierte Beschreibung der Probleme, die durch die in [!DNL Quality Patches Tool] (QPT) v1.1.82 verfügbaren Patches behoben wurden.

QPT v1.1.82 enthält die folgenden Patches:

1. **ACP2E-4815**: Behebt mehrere GraphQL-Probleme, die zu PHP-Ausnahmen in Protokollen, einer korrekten Zuordnung von Bestellungen zu Kundenkonten, die nach der Bestellung über GraphQL erstellt wurden, und der Ausrichtung von Antworten mit GraphQL über HTTP-Spezifikationen geführt haben.
1. **[ACP2E-4695](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4695.md)**: Es wird das Problem behoben, dass der Katalogregel-Indexer zu viel Speicher verbraucht und nicht abgeschlossen werden kann, was zu Instabilität und Fehlern wegen zu wenig Arbeitsspeicher führt.
1. **[ACP2E-4194](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4194.md)**: Behebt das Problem, dass GraphQL-Antworten falsche HTTP-Status-Codes für ungültige, nicht autorisierte oder falsch formatierte Anfragen zurückgeben.
1. **[ACP2E-4547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4547.md)**: Es wurde ein Problem behoben, bei dem ein Administrator bzw. eine Administratorin **[!UICONTROL Add Products By SKU]** im Admin nicht verwenden kann, um Produkte aus dem Standardkatalog einer Bestellung für eine Firma hinzuzufügen, die einer Kundengruppe zugewiesen wurde, die nicht mit einem freigegebenen Katalog verknüpft ist.
1. **[ACP2E-4682](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4682.md)**: Es wird das Problem behoben, dass beim Besuch einer Storefront-Seite, die den Status des Angebots `isActive` überprüft, bei jedem Laden der Seite leere Anführungszeichen erstellt.
1. **[ACP2E-4593](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4593.md)**: Behebt das Problem, dass die für Website-Einschränkungen angezeigte CMS-Seite auf sekundären Websites in Bereitstellungen mit mehreren Websites falsch sein kann.
1. **[ACP2E-4698](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4698.md)**: Es wird das Problem behoben, dass durch die erneute Bearbeitung eines Bildes in Page Builder-Textinhalten eine absolute Medien-URL gespeichert werden kann, anstatt eine portable Medienanweisung beizubehalten.
1. **[ACP2E-4797](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4797.md)**: Es wird ein Problem behoben, bei dem die Eingabe von 4-Byte-Unicode-Zeichen in den WYSIWYG-Editor oder Page Builder-Inhalt in der Admin fälschlicherweise blockiert wird, selbst wenn die Datenbank so konfiguriert ist, dass sie UTF8MB4 unterstützt.
1. **[ACP2E-4748](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4748.md)**: Behebt das Problem, dass der Ablauf von Belohnungspunkten in Geschäften mit einem großen Belohnungspunktverlauf langsam abläuft, was zu Verzögerungen bei ablaufenden Belohnungspunkten führt.
1. **[ACP2E-4840](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4840.md)**: Es wurde ein Problem behoben, bei dem der in der GraphQL-Abfrage `products` angeforderte Mengenwert null zurückgibt.
1. **[ACP2E-4799](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4799.md)**: Es wird ein Problem behoben, bei dem die GraphQL-Abfrage `requisition_lists` einen `total_count`-Wert zurückgibt, der nur die Anzahl der Elemente auf der aktuellen Seite anstelle der Gesamtzahl der Anforderungslisten widerspiegelt, die den Abfragekriterien entsprechen.
1. **[ACP2E-4805](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4805.md)**: Es wurde ein Problem behoben, bei dem Checkout-API-Anfragen für konfigurierbare Produkte mit vielen untergeordneten Produkten erheblich langsamer werden, wenn das erste verkaufbare untergeordnete Produkt spät in der Liste angezeigt wird.
1. **[ACP2E-4870](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4870.md)**: Es wurde das Problem behoben, dass E-Mail-Benachrichtigungen bei Produktanzeigen die E-Mail-Einstellungen für die Store-Ansicht ignorieren.
1. **[ACP2E-4875](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4875.md)**: Es wurde ein Problem behoben, durch das beim Anzeigen von Kundenkonten mit großen Adressbüchern im Admin unerwartet Admin-Benutzer abgemeldet wurden.
1. **[ACP2E-4894](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4894.md)**: Es wurde das Problem behoben, dass neue Bestellungen verzögert in den Auftragsverwaltungsrastern von Admin angezeigt wurden, wenn **[!UICONTROL Asynchronous Indexing]** in Stores mit hohem Volumen aktiviert ist.
1. **ACP2E-4981**: Es wird ein Problem behoben, bei dem Page Builder-Produktkarussells Produkte in einer Reihenfolge anzeigen, die nicht der in der Admin festgelegten Position entspricht, und konfigurierbare Produkte einschließen, wenn übereinstimmende untergeordnete Produkte einzeln sichtbar sind.

Navigieren Sie im Menü links zu einer bestimmten Patch-Seite.
