---
title: 'ACSD-57045: URL-Neuschreibungen führen zu unendlicher Seitenschleife, nachdem [!UICONTROL Website Root] von [!UICONTROL Hierarchy] deaktiviert wurde'
description: Wenden Sie den Patch ACSD-57045 an, um das Adobe Commerce-Problem zu beheben, bei dem URL-Neuschreibungen zu unendlicher Seitenschleife führen, nachdem [!UICONTROL Website Root] in [!UICONTROL Hierarchy] deaktiviert wurde.
feature: CMS
role: Admin, Developer
exl-id: 7beaee40-a392-4644-917e-c507e79bddcc
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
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
source-wordcount: '481'
ht-degree: 0%
---
# ACSD-57045: URL-Neuschreibungen führen zu unendlicher Seitenschleife, nachdem [!UICONTROL Website Root] von [!UICONTROL Hierarchy] deaktiviert wurde

Der Patch „ACSD-57045“ behebt das Problem, dass URL-Neuschreibungen zu unendlicher Seitenschleife führen, nachdem **[!UICONTROL Website Root]** für **[!UICONTROL Hierarchy]** deaktiviert wurde. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.49 installiert ist. Die Patch-ID ist ACSD-57045. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.5.0 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.6-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.5 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

URL-Neuschreibungen führen zu einer unendlichen Seitenschleife, nachdem die Auswahl von **[!UICONTROL Website Root]** für **[!UICONTROL Hierarchy]** aufgehoben wurde.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie eine CMS-Seite mit dem Namen *Test-Parent*.
1. Erstellen Sie eine Seite mit dem Namen *Test-Child*, wählen Sie im Abschnitt **[!UICONTROL Hierarchy]** **[!UICONTROL Website Root]** > **[!UICONTROL Parent]** aus und speichern Sie.
1. Navigieren Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]**.
1. Beachten Sie, dass es zwei neue Neuschreibungen gibt:
   * Anfragepfad an *Test-Parent*, der auf *cms/page/view/page_id/ID_NUMBER_FOR_PAGE* verweist
   * Anfragepfad an *Test-Child*, der auf *cms/page/view/page_id/ID_NUMBER_FOR_PAGE* verweist
1. Besuchen Sie die Storefront und fügen Sie *test-child* zur URL hinzu. Sie sollten die untergeordnete Seite sehen.
1. Tun Sie dasselbe, aber fügen Sie *test-parent/test-child/* zur URL hinzu und sehen Sie dieselbe Seite.
1. Wechseln Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]** und wählen Sie **[!UICONTROL Add URL Rewrite]** aus. Wählen Sie die folgenden Einstellungen aus:
   * Typ: *Benutzerdefiniert*
   * Anfragepfad: *test-parent/test-child*
   * Zielpfad: *test-child*
   * Weiterleitungstyp: *Dauerhaft (301)*
1. Besuchen Sie den Pfad *test-parent/test-child* und Sie sollten zu *test-child* weitergeleitet werden.
1. Untergeordnete Seite bearbeiten (**[!UICONTROL Content]** > **[!UICONTROL Elements]** > **[!UICONTROL Pages]** > Untergeordnetes Element auswählen und **[!UICONTROL Edit]** auswählen).
1. Lassen Sie im Abschnitt **[!UICONTROL Hierarchy]** *Test-Parent* ausgewählt, heben Sie jedoch die Auswahl von **[!UICONTROL Website Root]** auf und speichern Sie.
1. Wechseln Sie zu **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]** und beachten Sie, dass die ursprüngliche *test-child* zu *cms/page/view/page_id*-Umleitung fehlt. An diesem Punkt wird sie durch einen Pfad ersetzt, der auf das *test-child* zu *test-parent/test-child* verweist.
1. Besuchen Sie die Storefront und versuchen Sie, die Seite *Test-Child* zu besuchen.

<u>Erwartete Ergebnisse</u>:

Die Seite *Test-Child* wird geöffnet.

<u>Tatsächliche Ergebnisse</u>:

Die Seite *Test-Child* wird nicht geöffnet. Der Browser versucht, die Seite *test-parent/test-child* in einer Endlosschleife zu öffnen.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
