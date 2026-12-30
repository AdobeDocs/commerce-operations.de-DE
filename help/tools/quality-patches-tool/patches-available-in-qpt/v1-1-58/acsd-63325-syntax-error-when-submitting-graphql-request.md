---
title: 'ACSD-63325: Syntaxfehler: Unerwarteter <EOF>-Fehler beim Senden einer leeren [!DNL GraphQL]-Anfrage'
description: Wenden Sie den Patch „ACSD-63325“ an, um das Adobe Commerce-Problem zu beheben, bei dem beim Senden einer leeren [!DNL GraphQL]-Anfrage ein Syntaxfehler auftritt.
feature: GraphQL
Role: Admin, Developer
exl-id: a83a8c5f-a43a-4733-a601-7b92656e5325
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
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
source-wordcount: '256'
ht-degree: 0%
---
# ACSD-63325: Fehler „Syntaxfehler: Unerwarteter &lt; EOF >&quot; beim Senden einer leeren [!DNL GraphQL]-Anfrage

Mit dem Patch „ACSD-63325“ wird das Problem behoben, dass beim Senden einer leeren [!DNL GraphQL]-Anfrage der Fehler „Syntaxfehler: Unerwarteter &lt; EOF >&quot; und ein Nicht-200-Antwort-Code zurückgegeben wurden. Dieser Patch ist verfügbar, wenn [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 installiert ist. Die Patch-ID ist ACSD-63325. Beachten Sie, dass das Problem voraussichtlich in Adobe Commerce 2.4.8 behoben wird.

## Betroffene Produkte und Versionen

**Der Patch wird für Adobe Commerce-Version:** erstellt

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7-p3

**Kompatibel mit Adobe Commerce-Versionen:**

* Adobe Commerce (alle Bereitstellungsmethoden) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problem

Beim Senden einer leeren [!DNL GraphQL]-Anfrage tritt anstelle des Antwort-Codes 200 ein interner HTTP-Server-Fehler auf.

<u>Schritte zur Reproduktion</u>:

1. Leere GraphQL-Anfrage senden

   ```graphql
   curl -i -X OPTIONS http://commerce.local/graphql
   ```

<u>Erwartete Ergebnisse</u>:

Der Antwort-Code für die Anfrage lautet 200.

```shell
curl -i -X OPTIONS http://commerce.local/graphql
```

<u>Tatsächliche Ergebnisse</u>:

Ein interner 500-Server-Fehler tritt auf, wie dargestellt:

```text
HTTP/1.1 500 Internal Server Error
```

## Patch anwenden

Verwenden Sie je nach Bereitstellungsmethode die folgenden Links, um einzelne Patches anzuwenden:

* Adobe Commerce oder Magento Open Source On-Premise: [[!DNL Quality Patches Tool] > Nutzung](/help/tools/quality-patches-tool/usage.md) im [!DNL Quality Patches Tool]-Handbuch.
* Adobe Commerce in Cloud-Infrastruktur: [Upgrades und Patches > Patches anwenden](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) im Handbuch zu Commerce in Cloud-Infrastruktur.

## Verwandtes Lesen

Weitere Informationen zu [!DNL Quality Patches Tool] finden Sie unter:

* [[!DNL Quality Patches Tool]: Ein Selbstbedienungs-Tool für Qualitäts-Patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) im Tools-Handbuch.
