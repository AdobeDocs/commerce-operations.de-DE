---
title: 'ACSD-64627: Benutzerdefinierte Kundenattribute können nicht in [!UICONTROL Company Structure] gespeichert werden.'
description: Wenden Sie den Patch „ACSD-64627“ an, um das Adobe Commerce-Problem zu beheben, bei dem benutzerdefinierte Kundenattribute beim Hinzufügen oder Bearbeiten von Benutzenden in [!UICONTROL Company Structure] nicht gespeichert werden können.
feature: B2B
role: Admin, Developer
exl-id: 8e7dd72e-c21e-46cf-8e2b-9dccedfd8b04
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '337'
ht-degree: 0%
---
# ACSD-64627: Benutzerdefinierte Kundenattribute können nicht in [!UICONTROL Company Structure] gespeichert werden.

Der Patch „ACSD-64627“ behebt das Problem, dass benutzerdefinierte Kundenattribute beim Hinzufügen oder Bearbeiten von Benutzern auf der Seite **[!UICONTROL Company Structure]** nicht gespeichert werden können. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.63 installiert ist. Die Patch-ID ist ACSD-64627. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.9 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3, 2.4.7-p4, 2.4.8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p8, 2.4.7-p3, 2.4.7-p4, 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Benutzerdefinierte Kundenattribute werden beim Hinzufügen oder Bearbeiten von Benutzern auf der Seite **[!UICONTROL Company Structure]** nicht gespeichert.

<u>Schritte zur Reproduktion</u>:

1. Installieren Sie eine Adobe Commerce-Instanz mit aktivierten B2B-Funktionen.
1. Erstellen Sie ein neues Kundenattribut mit dem Namen *custom_upload* und der Einstellung **[!UICONTROL Input Type]** für *[!UICONTROL File (attachment)]*.
1. Erstellen Sie ein weiteres Kundenattribut mit dem Namen *image_attachment*, wobei **[!UICONTROL Input Type]** auf *[!UICONTROL Image File]* gesetzt ist.
1. Legen Sie **[!UICONTROL Show on Storefront]** auf *Ja* fest, um beide Attribute in der Storefront sichtbar zu machen. Select - alle Formulare:
   * Kundenregistrierung
   * Kundenkonto bearbeiten
   * Admin-Checkout
1. Neue Firma erstellen und aktivieren.
1. Melden Sie sich bei der Storefront als Unternehmensadministrator an.
1. Navigieren Sie zu **[!UICONTROL Customer Account]** > **[!UICONTROL Company Structure]** oder **[!UICONTROL Customer Account]** > **[!UICONTROL Company Users]**.
1. Klicken Sie auf **[!UICONTROL Add New User]**.
1. Klicken Sie auf **[!UICONTROL Upload]** für das Attribut *custom_upload*.
1. Klicken Sie auf **[!UICONTROL Select file]** für das Attribut *image_attachment*.

<u>Erwartete Ergebnisse</u>:

Der Datei-Explorer wird für beide Attribute geöffnet. Beim Speichern werden Werte gespeichert und Dateien erfolgreich hochgeladen.

<u>Tatsächliche Ergebnisse</u>:

Schaltflächen reagieren nicht. Es wird kein Datei-Explorer geöffnet oder Daten werden gespeichert.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
