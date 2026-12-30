---
title: 'ACSD-66965: Option [!UICONTROL Print] auf Seite [!UICONTROL Requisition List] verursacht einen Fehler'
description: Wenden Sie den Patch „ACSD-66965“ an, um ein Problem in Adobe Commerce zu beheben, bei dem die Option [!UICONTROL Print] auf der Seite [!UICONTROL Requisition List] einen Fehler verursacht.
feature: B2B
role: Admin, Developer
type: Troubleshooting
exl-id: ccd0920a-074c-4851-a45a-09c43b04fe64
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
source-wordcount: '279'
ht-degree: 0%
---
# ACSD-66965: Option **[!UICONTROL Print]** auf Seite **[!UICONTROL Requisition List]** verursacht einen Fehler

Der Patch „ACSD-66965“ behebt das Problem, dass die Option **[!UICONTROL Print]** auf der Seite **[!UICONTROL Requisition List]** einen Fehler verursacht. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 installiert ist. Die Patch-ID ist ACSD-66965. Dieses Problem wird voraussichtlich in Adobe Commerce 2.4.9 behoben.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.8

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Die Option **[!UICONTROL Print]** auf der Seite **[!UICONTROL Requisition List]** verursacht einen Fehler aufgrund eines Null-Objektverweises in `Grid.php`.

<u>Schritte zur Reproduktion</u>:

1. Wechseln Sie zu **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL B2B Features]**.
1. **[!UICONTROL Enable Company]**, **[!UICONTROL Enable Shared Catalog]** und **[!UICONTROL Enable Requisition List]** auf `Yes` setzen.
1. Erstellen Sie zwei einfache Produkte.
1. Melden Sie sich bei der Storefront an und öffnen Sie die Seite **[!UICONTROL My Account]**.
1. Anforderungsliste erstellen.
1. Beide Produkte der Anforderungsliste zuweisen.
1. Rufen Sie die Anforderungsliste auf und listen Sie die Produkte auf.
1. Klicken Sie auf **[!UICONTROL Print]**.

<u>Erwartete Ergebnisse</u>:

Die Option **[!UICONTROL Print]** auf der Seite **[!UICONTROL Requisition List]** zeigt die Druckvorschau ohne Fehler an.

<u>Tatsächliche Ergebnisse</u>:

Die folgende Fehlermeldung wird angezeigt: *Bei der Ausführung der Anwendung ist ein Fehler aufgetreten. Weitere Informationen finden Sie im Ausnahmenprotokoll.*

```text
Call to a member function setCollection() on null in /vendor/magento/module-requisition-list/Block/Requisition/View/Items/Grid.php:146
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
