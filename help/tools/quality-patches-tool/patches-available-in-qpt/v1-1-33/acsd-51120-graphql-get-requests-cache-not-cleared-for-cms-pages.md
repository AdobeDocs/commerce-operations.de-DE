---
title: 'ACSD-51120: GraphQL-GET-Anfrage-Cache nicht gelöscht für CMS-Seiten, die CMS-Blöcke enthalten'
description: Wenden Sie den Patch ACSD-51120 an, um das Adobe Commerce-Problem zu beheben, bei dem der Cache für GraphQL-GET-Anfragen für CMS-Seiten, die CMS-Blöcke enthalten, nicht gelöscht wird.
exl-id: e1b84db0-2441-4729-aeeb-8486a623aebf
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '378'
ht-degree: 0%
---
# ACSD-51120: GraphQL-GET-Anfrage-Cache nicht gelöscht für CMS-Seiten, die CMS-Blöcke enthalten

Mit dem Patch „ACSD-51120“ wird das Problem behoben, dass der GraphQL-GET-Anforderungs-Cache für CMS-Seiten mit CMS-Blöcken, die über ein Staging-Update aktualisiert werden, nicht gelöscht wird. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 installiert ist. Die Patch-ID ist ACSD-51120. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.7 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.2-p2

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.3.7 - 2.4.2-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Der GraphQL-GET-Anforderungs-Cache wird nicht für CMS-Seiten geleert, die CMS-Blöcke enthalten, die über eine Staging-Aktualisierung aktualisiert werden.

<u>Schritte zur Reproduktion</u>:

1. Erstellen Sie einen CMS-Block.
1. Fügen Sie den CMS-Block mithilfe von [!DNL Page Builder] in eine CMS-Seite ein.
1. Rufen Sie die CMS-Seite mithilfe der angegebenen GraphQL-Abfrage mithilfe einer GET-Anfrage ab:

   ```GraphQL
   {
   cmsPage( identifier: "<CMS PAGE IDENTIFIER>") {
       content
       content_heading
       identifier
       meta_description
       meta_keywords
       meta_title
       page_layout
       title
       url_key
   }
   }
   ```

1. Stellen Sie sicher, dass die GraphQL-Antwort in [!DNL Varnish] zwischengespeichert ist.
1. Erstellen Sie eine geplante Aktualisierung für den Block.
1. Warten Sie, bis das geplante Update angewendet wird, und führen Sie den Cron-Auftrag aus, um das geplante Update anzuwenden.
1. Rufen Sie die CMS-Seite mithilfe der angegebenen GraphQL-Abfrage mithilfe einer GET-Anfrage erneut ab.

<u>Erwartete Ergebnisse</u>:

Die Antwort zeigt den aktualisierten Inhalt an.

<u>Tatsächliche Ergebnisse</u>:

Die Antwort zeigt weiterhin den alten Inhalt an.

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.


## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool] Freigegeben: Ein neues Tool zur Selbstbedienung hochwertiger Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in der Support-Wissensdatenbank.
* [Überprüfen Sie mithilfe von  [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) im [!UICONTROL Quality Patches Tool]-Handbuch, ob für Ihr Adobe Commerce-Problem ein Patch verfügbar ist.


Weitere Informationen zu anderen in QPT verfügbaren Patches finden Sie unter [[!DNL Quality Patches Tool]: Suchen nach Patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=de) im Handbuch [!DNL Quality Patches Tool].
