---
title: 'MDVA-41229: Im Backend verfügbare Bilder werden nach dem Import konfigurierbarer Produkte nicht im Frontend angezeigt'
description: Der Patch MDVA-41229 löst das Problem, dass im Backend verfügbare Bilder nach dem Import konfigurierbarer Produkte nicht im Frontend angezeigt werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.12 installiert ist. Die Patch-ID lautet MDVA-41229. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.
feature: Data Import/Export, Configuration, Products
role: Admin
exl-id: 894fdc5b-545c-4ed8-ae1b-573d1d8d3cd6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '657'
ht-degree: 3%
---
# MDVA-41229: Im Backend verfügbare Bilder werden nach dem Import konfigurierbarer Produkte nicht im Frontend angezeigt

Der Patch MDVA-41229 löst das Problem, dass im Backend verfügbare Bilder nach dem Import konfigurierbarer Produkte nicht im Frontend angezeigt werden. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.12 installiert ist. Die Patch-ID lautet MDVA-41229. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.2-p2 und 2.4.3-p1

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.0 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Im Backend verfügbare Bilder werden nach dem konfigurierbaren Produktimport nicht im Frontend angezeigt.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie eine saubere Adobe Commerce.
1. Fügen Sie ein benutzerdefiniertes Attribut hinzu, indem Sie zu **Stores** > **Attribute** > **Produkt** > **Neues Attribut hinzufügen** mit den folgenden Einstellungen gehen:

   * Eigenschaften:
     * Attributeigenschaften:

       * Standardbezeichnung: Größe festlegen
       * Katalogeingabetyp für Store-Inhaber: Textmuster
       * Erforderliche Werte: Nein
       * Produktvorschau-Bild aktualisieren: Ja

     * Farbfeld verwalten (Werte Ihres Attributs):

       | Ist Standard | Admin-Farbfeld | Administratorbeschreibung | Standard-Farbfeld für Store-Ansicht | Beschreibung der Standardspeicheransicht |
       |---|---|---|---|---|
       | Nein | 4 | 4 | 4 | 4 |
       | Nein | 24 | 24 | 24 | 24 |
       | Nein | 30 | 30 | 30 | 30 |
       | Nein | 60 | 60 | 60 | 60 |
       | Nein | 68 | 68 | 68 | 68 |

     * Erweiterte Attributeigenschaften:

       * Attributcode: set_size
       * Bereich: Global
       * Eindeutiger Wert: Nein
       * Eingabevalidierung für Store-Inhaber: Keine
       * Zu Spaltenoptionen hinzufügen: Nein
       * Verwendung in Filteroptionen: Nein

   * Verwalten von Kennzeichnungen:

     * Titel verwalten (Größe, Farbe usw.)

       * Standardmäßige Store-Ansicht: Größe festlegen

   * Storefront-Eigenschaften:

     * In Suche verwenden: Ja
     * Suchgewichtung: 1
     * In der erweiterten Suche sichtbar: Nein
     * Vergleichbar auf Storefront: Ja
     * Verwendung in der mehrschichtigen Navigation: Filterbar (mit Ergebnissen)
     * Verwendung in Suchergebnissen - mehrschichtige Navigation: Ja
     * Verwendung für Bedingungen der Promo-Regel: Nein
     * Auf Katalogseiten in der Storefront sichtbar: Ja
     * In der Produktliste verwendet: Ja
     * Wird für die Sortierung in der Produktliste verwendet: Nein

1. Fügen Sie dieses Attribut dem Standardattributsatz innerhalb der Produktdetailgruppe hinzu (**Stores** > **Attribute** > **Attributsatz**).
1. Laden Sie Bilder herunter, die in den Var-Ordner im Stammverzeichnis von Adobe Commerce festgelegt wurden.
1. Wechseln Sie zu **System** > **Datenübertragung** > und importieren Sie die Datei mit den folgenden Optionen:

   * Importeinstellungen:

     * Entitätstyp: Produkte

   * Importverhalten:

     * Importverhalten: Hinzufügen/Aktualisieren
     * Validierungsstrategie: Bei Fehler anhalten
     * Anzahl der zulässigen Fehler: 1
     * Feldtrennzeichen: `;`
     * Trennzeichen für mehrere Werte: `,`
     * Konstanter Attributwert: EMPTYVALUE
     * Einschließungsfelder: nicht markiert

   * Zu importierende Datei:

     * Zu importierende Select-Datei
     * Dateiordner für Bilder: Leer lassen

1. Wechseln Sie zur Storefront auf die Seite `/product-set.html` und wählen Sie eine andere Größe aus. Für die Größe 24 festlegen wird es keine Galerie geben.

<u>Erwartete Ergebnisse</u>:

Die Galerie für alle einfachen Produkte innerhalb eines konfigurierbaren Produkts ist mit allen zugehörigen Bildern sichtbar.

<u>Tatsächliche Ergebnisse</u>:

Es gibt keine Galerie für die Produkte.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
