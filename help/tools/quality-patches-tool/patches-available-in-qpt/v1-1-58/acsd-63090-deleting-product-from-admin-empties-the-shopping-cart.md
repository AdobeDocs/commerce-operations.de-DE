---
title: 'ACSD-63090: Beim Löschen eines Produkts aus der Administratorliste wird der Warenkorb geleert'
description: Wenden Sie den Patch ACSD-63090 an, um das Adobe Commerce-Problem zu beheben, bei dem die Artikel im Warenkorb eines Kunden verschwanden, weil ein Produkt gelöscht wurde, nachdem es zum Warenkorb hinzugefügt wurde.
feature: Shopping Cart, Quotes
role: Admin, Developer
exl-id: c07778cb-390f-4202-9539-7bb159e4b714
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '329'
ht-degree: 0%
---
# ACSD-63090: Beim Löschen eines Produkts aus der Administratorliste wird der Warenkorb geleert

Mit dem Patch ACSD-63090 wird das Problem behoben, dass die Artikel im Warenkorb eines Kunden verschwanden, weil ein Produkt aus Admin gelöscht wurde, nachdem es zum Warenkorb hinzugefügt wurde. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-63090. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Artikel im Warenkorb verschwinden, wenn ein Produkt gelöscht wird, nachdem es zum Warenkorb hinzugefügt wurde.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein konfigurierbares Produkt mit zwei untergeordneten Produkten.
1. Melden Sie sich als registrierter Kunde an.
1. Fügen Sie beide untergeordneten Produkte zum Warenkorb hinzu.
1. Melden Sie sich vom Konto ab.
1. Löschen Sie eines der untergeordneten Produkte aus dem Katalog.
1. Aktualisieren Sie den Preis des anderen untergeordneten Produkts mithilfe der -API.

<u>Erwartete Ergebnisse</u>:

Das verbleibende Produkt wird im Warenkorb angezeigt und das vorhandene Angebot wird in der Datenbanktabelle `quote` aktualisiert.

<u>Tatsächliche Ergebnisse</u>:

* Der Miniwagen ist leer.
* In der Datenbanktabelle `quote` wird ein neuer Anführungssatz generiert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
