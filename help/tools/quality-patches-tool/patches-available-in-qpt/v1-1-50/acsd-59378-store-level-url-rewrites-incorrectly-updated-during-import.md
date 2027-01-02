---
title: 'ACSD-59378: Neuschreibungen auf Speicherebene [!DNL URL] wurden beim Import falsch aktualisiert'
description: Wenden Sie den Patch ACSD-59378 an, um das Adobe Commerce-Problem zu beheben, bei dem die Neuschreibungen auf Store-Ebene [!DNL URL] beim Import fälschlicherweise aktualisiert werden.
feature: Data Import/Export
role: Admin, Developer
exl-id: dc54d810-dcc6-42c6-a877-d00d3cf4f9a5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
source-wordcount: '335'
ht-degree: 0%
---
# ACSD-59378: Neuschreibungen auf Speicherebene [!DNL URL] wurden beim Import falsch aktualisiert

Der Patch „ACSD-59378“ behebt das Problem, dass die Neuschreibungen auf Speicherebene [!DNL URL] beim Import fälschlicherweise aktualisiert werden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 installiert ist. Die Patch-ID ist ACSD-59378. Beachten Sie, dass dieses Problem in Adobe Commerce 2.4.7 behoben wurde.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5-p5

**Kompatibel mit Adobe Commerce-Versionen:**

Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5x (alle Versionen von 2.4.5)

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Neuschreibungen auf Speicherebene [!DNL URL] werden beim Import fälschlicherweise aktualisiert.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie ein Produkt mit `url_key = key_default` im Bereich **Alle Store-Ansichten**.
1. Legen Sie `url_key = key_store` im Bereich **Standardmäßige Store-Ansicht** fest.
1. Exportieren Sie das Produkt.
1. Importieren Sie eine [!DNL CSV]-Datei für dieses Produkt mit den folgenden Daten:
   * Die Spalte `store_view_code` ist auf *leer* festgelegt, sodass sie für den Bereich **Alle Store-Ansichten** gilt.
   * `url_key` ist auf den Standardschlüssel *`key_default`* festgelegt.

<u>Erwartete Ergebnisse</u>:

[!DNL URL] Neuschreibungen werden nur für Store-Ansichten neu generiert, bei denen es keine überschriebenen `url_key` gibt (für die der Standard `url_key` gilt).

<u>Tatsächliche Ergebnisse</u>:

`key_store` [!DNL URL] Neuschreibungen werden gelöscht, aber die [!DNL URL] Neuschreibungen auf der **Standard-Store-Ansicht**-Ebene für das Produkt sind weiterhin auf *`key_store`* festgelegt.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
