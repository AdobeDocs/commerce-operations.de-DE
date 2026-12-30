---
title: 'ACSD-65750: Abfrage „route“ von [!DNL GraphQL] gibt Produkte in Content-Typ [!DNL Page Builder] Produkte in ungeordneter Reihenfolge zurück'
description: Wenden Sie den Patch „ACSD-65750“ an, um das Adobe Commerce-Problem zu beheben, bei dem die GraphQL-Routenabfrage Produkte im Inhaltstyp [!DNL Page Builder] Produkte in der falschen Reihenfolge zurückgibt.
feature: GraphQL, Page Builder, Products
role: Admin, Developer
type: Troubleshooting
exl-id: 3aee28e1-1293-42d0-a62c-5021e8f75518
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 0%
---
# ACSD-65750: Abfrage „route“ von [!DNL GraphQL] gibt Produkte in Content-Typ [!DNL Page Builder] Produkte in ungeordneter Reihenfolge zurück

Der Patch „ACSD-65750“ behebt das Problem, dass die Abfrage „route“ von [!DNL GraphQL] Produkte im Inhaltstyp &quot;[!DNL Page Builder] Produkte“ nicht in der richtigen Reihenfolge zurückgibt. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 installiert ist. Die Patch-ID ist ACSD-65750. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p4

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p1 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Abfrage „Route“ von [!DNL GraphQL] gibt bei Verwendung des Inhaltstyps [!DNL Page Builder] Produkte keine Produkte in der richtigen Sortierreihenfolge zurück.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine neue Kategorie und einige Produkte im Katalog und verknüpfen Sie die Produkte mit dieser Kategorie.
1. Navigieren Sie zu **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**, bearbeiten Sie die erstellte Kategorie und öffnen Sie die Registerkarte **[!UICONTROL Products in Category]**.
1. Benutzerdefiniertes **[!UICONTROL Position]** für jedes Produkt in dieser Kategorie festlegen.
1. Speichern Sie die Kategorie und führen Sie eine Neuindizierung aus.
1. Navigieren Sie zu **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]** und klicken Sie auf **[!UICONTROL Add New Page]**.
1. Erweitern Sie die Registerkarte **[!UICONTROL Content]** und klicken Sie dann auf **[!UICONTROL Edit with Page Builder]**.
1. Ziehen Sie ein **[!UICONTROL Row]**-Element in den Inhaltsbereich und ziehen Sie dann ein **[!UICONTROL Products]**-Element in die Zeile.
1. Konfigurieren Sie das Element Produkte wie folgt:
   * **[!UICONTROL Select Products By]**: *Kategorie*
   * **[!UICONTROL Category]**: *Select die neu erstellte Kategorie*
   * **[!UICONTROL Sort By]**: *Position*
1. Wechseln Sie zur Registerkarte **[!UICONTROL Search Engine Optimization]** und legen Sie das **[!UICONTROL URL Key]** auf *test-widget* fest.
1. Speichern Sie die Seite.
1. Die folgende [!DNL GraphQL]-Anfrage stellen:

```graphql
query {
  route(url: "/test-widget") {
    relative_url
    redirect_code
    type
    ... on CmsPage {
      identifier
      content
      __typename
    }
    ... on ProductInterface {
      uid
      __typename
    }
    ... on CategoryInterface {
      uid
      __typename
    }
    __typename
  }
}
```

<u>Erwartete Ergebnisse</u>:

Das System gibt Produkte in der Reihenfolge zurück, die durch ihre Kategorieposition definiert ist.

<u>Tatsächliche Ergebnisse</u>:

Das System gibt Produkte in einer Reihenfolge zurück, die nicht mit ihrer Kategorieposition in der GraphQL-Antwort übereinstimmt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
