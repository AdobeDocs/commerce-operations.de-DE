---
title: 'MDVA-39181: Zugehörige Produktregeln zeigen Produkte aus der Kategorie in der Regel nicht definiert an'
description: Der Patch MDVA-39181 löst das Problem, dass verwandte Produktregeln Produkte aus einer Kategorie anzeigen, die in der Regel nicht definiert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/de/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.10 installiert ist. Die Patch-ID lautet MDVA-39181. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.
feature: Categories, Products
role: Admin
exl-id: 98f65b7d-2cb3-49ff-95ef-c23a922e49f2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 0%
---
# MDVA-39181: Zugehörige Produktregeln zeigen Produkte aus der Kategorie in der Regel nicht definiert an

Der Patch MDVA-39181 löst das Problem, dass verwandte Produktregeln Produkte aus einer Kategorie anzeigen, die in der Regel nicht definiert ist. Dieser Patch ist verfügbar, wenn das [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.10 installiert ist. Die Patch-ID lautet MDVA-39181. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.5 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.1 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Verwandte Produktregeln zeigen Produkte aus Kategorien an, die in der Regel nicht definiert sind.

<u>Voraussetzungen</u>:

Installieren von Beispieldaten.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine Attributmarke und fügen Sie sie zum **oberen Attributsatz** hinzu.
1. Wählen Sie **Josie**-, **Augusta**- und **Ingrid**-Jacken, die Sie der Marke Kitty aus der Kategorie **Frauen** > **Oberteile** > **Jacken** hinzufügen möchten.
1. Wählen Sie **Beaumont**-, **Hyperion**- und **Kenobi**-Jacken, die Sie der Marke Kitty aus **Men** > **Tops** > **Jackenkategorie** hinzufügen möchten.
1. Erstellen eines zugehörigen Produkts mit:

   ```markdown
   Apply To: Related Products
   Customer Segments: All
   ```

   * Passende Produkte:

   ```markdown
   If ALL of these conditions are TRUE
     Category is {}
     Brand is {}
   ```

   * Anzuzeigende Produkte:

   ```markdown
   If ALL of these conditions are TRUE
      Product Category is the same as Matched Product Category
      Product brand is Matched Product Brand
   ```

1. Öffnen Sie SKU WJ04 vom Frontend und überprüfen Sie die zugehörigen Produkte.
1. Aktualisieren Sie die Kategorie-ID von **Frauen** > **Oberteile** > **Jacken**, falls sie von dieser abweicht.

<u>Erwartete Ergebnisse</u>:

Nur Produkte derselben Marke und derselben untergeordneten Kategorie werden in verwandten Produkten angezeigt.

<u>Tatsächliche Ergebnisse</u>:

Verwandte Produkte werden von derselben Marke, aber von einer zufälligen übergeordneten Kategorie angezeigt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zum Quality Patches Tool finden Sie unter:

* [Tool für Qualitäts-Patches veröffentlicht: Ein neues Tool zur Selbstbedienung von Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe des Quality Patches Tool](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!DNL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.

Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
